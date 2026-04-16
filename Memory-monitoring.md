# Memory Monitoring of the payload process

## Overview

The pilot monitors the resource usage of ATLAS payload processes using **prmon** (Process Monitor), a lightweight tool that periodically samples memory, CPU, and I/O metrics for a process tree. The monitoring runs as a background utility alongside the payload and produces structured output files that the pilot reads and forwards to PanDA as job metrics.

The internal name used throughout the pilot codebase for this facility is `MemoryMonitor`. The actual executable launched is `prmon`, set up via ALRB (`lsetup prmon`). A legacy format produced by an older `MemoryMonitor` binary is also understood by the parser for backward compatibility.

---

## Configuration

Memory monitoring is enabled by a single entry in the Pilot configuration:

**`pilot/user/atlas/default.cfg`** (and `pilot/util/default.cfg`):

```ini
# Utility commands that may be launched by the pilot before payload, with payload, after payload or with stagein
# E.g. MemoryMonitor is used as an internal name. The actual command is 'prmon'
utility_after_payload_started: MemoryMonitor
```

This value is read at runtime by `get_utility_after_payload_started()` in `pilot/user/atlas/common.py`. Setting it to an empty string disables memory monitoring entirely.

---

## Execution Lifecycle

### 1. Payload Launch (trigger point)

Memory monitoring is classified as a `UTILITY_AFTER_PAYLOAD_STARTED` utility. This means it is launched by `utility_after_payload_started()` in `pilot/control/payloads/generic.py` shortly after the payload process has been started.

The call chain is:

```
generic.py: utility_after_payload_started(job)
  └─ atlas/common.py: get_utility_commands(order=UTILITY_AFTER_PAYLOAD_STARTED, job)
       └─ get_utility_after_payload_started()           # reads config: 'MemoryMonitor'
            → returns {'command': 'MemoryMonitor', ...}
  └─ atlas/common.py: get_utility_command_setup('MemoryMonitor', job)
       └─ atlas/utilities.py: get_memory_monitor_setup(pid, jobid, workdir, ...)
            └─ get_proper_pid(pid, jobid)               # resolve true in-container PID
            → returns (full_prmon_cmd_string, resolved_pid)
```

### 2. PID Resolution

The critical challenge on containerised sites is that the PID seen by the pilot from `Popen()` is the **pilot-side** container launcher process, not the payload process itself. prmon needs the **payload-side** PID (the process inside the container) to walk the correct process tree.

`get_proper_pid()` in `pilot/user/atlas/utilities.py` handles this:

- If `use_container=False`, the Popen PID is used directly.
- Otherwise, it polls in a loop (up to 120 × 5 s = 10 minutes) calling `get_pid_for_jobid(jobid)`, which:
  1. Calls `find_process_by_jobid(jobid)` via `pilot/util/psutils.py` (psutil-based lookup).
  2. Falls back to parsing `ps axfo pid,user,args` output, searching for the PanDA job ID string in the command line.
- If the payload process exits before the PID is resolved, the function returns `-1` and memory monitoring is skipped.
- Once the correct PID is found, `job.pgrp` is updated via `os.getpgid(pid)` to reflect the resolved process group.

### 3. Command Construction

`get_memory_monitor_setup()` builds the full shell command:

```python
setup = get_asetup(asetup=False) + 'lsetup prmon;'
options = f" --pid {pid} --filename {memory_monitor_output.txt}" \
          f" --json-summary {memory_monitor_summary.json} --interval 60"
cmd = "cd " + workdir + ";" + setup + "prmon" + options
```

The command:
- Changes to the job work directory.
- Sources the ALRB setup environment.
- Runs `lsetup prmon` to place the correct prmon binary on `PATH`.
- Launches `prmon` attached to the resolved payload PID, writing output every 60 seconds.

The `job.memorymonitor` field is set to `'prmon'` (extracted from the command string) and is used later to select the correct output parser.

### 4. Process Management

The launched prmon process handle is stored in `job.utilities`:

```python
job.utilities['MemoryMonitor'] = [proc, launch_count, full_command_string]
```

This structure is used by:
- The **job monitor thread** to detect if prmon has died and restart it if needed.
- `stop_utilities()` to terminate prmon cleanly at job end.

### 5. Graceful Shutdown

When the payload finishes, `stop_utilities()` in `generic.py` terminates prmon using **`SIGUSR1`** (not `SIGTERM`). prmon interprets `SIGUSR1` as a signal to write its final summary and exit cleanly, ensuring the complete `memory_monitor_summary.json` is written before the pilot reads it.

After signalling, `post_utility_command_action('MemoryMonitor', job)` calls `post_memory_monitor_action(job)` (`atlas/utilities.py`), which:
- Polls for up to 60 seconds (20 × 3 s) for `memory_monitor_summary.json` to appear in `job.workdir`.
- Copies the file to `$PILOT_HOME` so it is available outside the work directory.

---

## Output Files

prmon writes two files to the job work directory:

| File | Format | Updated | Purpose |
|---|---|---|---|
| `memory_monitor_output.txt` | Tab-separated text | Every 60 s (live) | Raw time-series measurements |
| `memory_monitor_summary.json` | JSON | On exit (via SIGUSR1) | Final aggregated max/avg values |

### `memory_monitor_output.txt` columns (prmon format)

```
Time  nprocs  nthreads  pss  rchar  read_bytes  rss  rx_bytes  rx_packets
      stime   swap      tx_bytes  tx_packets  utime  vmem  wchar  write_bytes  wtime
```

### `memory_monitor_summary.json` format

```json
{
  "Max": {"vmem": 40058624, "pss": 10340177, "rss": 16342012, "swap": 16235568,
          "rchar": 12345, "wchar": 6789, "read_bytes": 111, "write_bytes": 222},
  "Avg": {"vmem": 19384236, "pss": 5023500,  "rss": 6501489,  "swap": 5964997,
          "rchar": 9999,  "wchar": 4444, "read_bytes": 88,  "write_bytes": 99}
}
```

All memory values are in **bytes**. The pilot maps these to the PanDA node metrics `max_rss`, `max_vmem`, `max_pss`, `max_swap`, `avg_rss`, etc.

---

## Output Parsing

### Entry point

`get_memory_monitor_info(workdir, name)` in `pilot/user/atlas/utilities.py` is the top-level function called by job metrics collection. It:

1. Calls `get_memory_monitor_info_path(workdir)` to locate the best available file, in priority order:
   1. `memory_monitor_summary.json` in `workdir`
   2. `memory_monitor_summary.json` in `$PILOT_HOME`
   3. `memory_monitor_output.txt` in `workdir` (fallback, for mid-job snapshots)

2. Calls `get_memory_values(workdir, name)`:
   - If the path ends in `.json`: reads it directly with `read_json()`.
   - If the path ends in `.txt` and `name == 'prmon'`: calls `get_average_summary_dictionary_prmon(path)` to compute max/avg from the time series.
   - Otherwise: calls `get_average_summary_dictionary(path)` (legacy MemoryMonitor format parser).

3. Detects the monitor version from the key names in the JSON:
   - Keys like `maxRSS`, `maxVMEM` → **legacy MemoryMonitor** format.
   - Keys like `rss`, `vmem` → **prmon** format.

4. Fills and returns a `node` dictionary:

```python
node = {
    'max_rss':    ...,  'max_vmem':    ...,  'max_swap':    ...,  'max_pss':    ...,
    'avg_rss':    ...,  'avg_vmem':    ...,  'avg_swap':    ...,  'avg_pss':    ...,
    'tot_rchar':  ...,  'tot_wchar':   ...,  'tot_rbytes':  ...,  'tot_wbytes': ...,
    'rate_rchar': ...,  'rate_wchar':  ...,  'rate_rbytes': ...,  'rate_wbytes': ...,
}
```

---

## Relevant Source Files

| File | Role |
|---|---|
| `pilot/user/atlas/default.cfg` | Config: enables `MemoryMonitor` as a post-payload utility |
| `pilot/user/atlas/common.py` | Utility dispatch: `get_utility_commands()`, `get_utility_command_setup()`, `get_utility_command_execution_order()`, `get_utility_command_kill_signal()`, `post_utility_command_action()` |
| `pilot/user/atlas/utilities.py` | Core logic: `get_memory_monitor_setup()`, `get_proper_pid()`, `get_memory_monitor_info()`, `get_memory_values()`, all parsers, `post_memory_monitor_action()` |
| `pilot/control/payloads/generic.py` | Lifecycle: `utility_after_payload_started()`, `stop_utilities()` |
| `pilot/api/memorymonitor.py` | Service API wrapper (`MemoryMonitoring` class) |
| `pilot/info/jobdata.py` | Job state: `job.memorymonitor`, `job.utilities` |
| `pilot/util/psutils.py` | PID lookup: `find_process_by_jobid()`, `get_command_by_pid()` |

---

## Key Constants

| Constant | Value | Meaning |
|---|---|---|
| `UTILITY_AFTER_PAYLOAD_STARTED` | (int) | Execution order: launch after payload process is up |
| Sampling interval | 60 s | Hardcoded in `get_memory_monitor_setup()` |
| PID poll timeout | 120 × 5 s | Max wait for in-container PID in `get_proper_pid()` |
| Post-exit poll | 20 × 3 s | Max wait for summary JSON in `post_memory_monitor_action()` |
| Kill signal | `SIGUSR1` | Triggers prmon's clean-shutdown and final write |
