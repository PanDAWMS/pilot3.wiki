# Core dump analysis

When the pilot kills a payload for looping, it dumps the process that is most
likely to explain the loop and leaves everything needed to analyse that dump
afterwards in the job log. This page describes which files to look for and how
to read them.

## What the pilot leaves behind

All of the following are in the job log tarball
(`log.<dataset>.<n>.job.log.tgz.<m>`), which can be downloaded from BigPanDA
via the job page.

| File | Contents |
|---|---|
| `core.<pid>` | The core file itself, taken from the selected payload process. Absent if the dump was skipped or failed (see [When there is no core file](#when-there-is-no-core-file)). |
| `core.<pid>.analysis.txt` | **The instructions.** Everything needed to open the core file: which binary produced it, which release, which container, and the exact `gdb` command line. |
| `core.<pid>.gdb.txt` | Raw `gdb` output from the two dump phases: the thread backtraces and the Python backtrace, as captured on the worker node. Often enough on its own. |
| `looping_snapshots.log` | The snapshot series taken in the hours before the kill: CPU time, state, `wchan`, current syscall, RSS and a truncated backtrace per payload process, sampled repeatedly. This is what distinguishes a genuine loop (CPU advancing) from a hang (CPU frozen). |
| `pilotlog.txt` | Contains the same analysis block, the payload process inventory and the candidate ranking. |

**Start with `core.<pid>.analysis.txt`.** The core file is useless without it,
because `gdb` cannot open a core file unless it is told which binary produced
it, and that information only exists while the job is still running.

The same block is in `pilotlog.txt` under a greppable marker, so it can be read
without unpacking anything else:

```bash
grep -A 60 'CORE FILE ANALYSIS INFO' pilotlog.txt
```

Two other markers are worth knowing. `PAYLOAD PROCESS INVENTORY` gives the full
payload process tree at kill time with CPU time, RSS and which processes the
pilot excluded from consideration; `looping-dump` prefixes every message from
the dump subsystem, including the candidate ranking and why a particular
process was chosen.

## The analysis file

`core.<pid>.analysis.txt` looks like this:

```
CORE FILE ANALYSIS INFO
core file: core.28179
PanDA job id: 7292947663
pid: 28179
executable: /cvmfs/atlas.cern.ch/repo/sw/software/23.6/sw/lcg/releases/Python/3.9.12-9a1bc/x86_64-centos7-gcc11-opt/bin/python3.9
command line: python -tt athena.py runargs.generate.py
working directory: /srv
resident set at dump time: 1900 MB
host: cg-vwn392.simple-grid.lan
queue: UNI-SIEGEN-HEP
swRelease: Atlas-23.6.11
homePackage: AthGeneration/23.6.11
cmtConfig/platform: x86_64-centos7-gcc11-opt
transformation: Gen_tf.py

to analyse:
  gdb /cvmfs/.../bin/python3.9 core.28179
gdb output from the dump phases: core.28179.gdb.txt

IMPORTANT: run gdb inside a container of the same platform as the payload.
...

the payload container was started with:
  /bin/bash -c export ALRB_CONT_CHOME=...;source ${ATLAS_LOCAL_ROOT_BASE}/user/atlasLocalSetup.sh -c $thePlatform ...

release setup (as used by the pilot):
  export ATLAS_LOCAL_ROOT_BASE=...;source ...;source $AtlasSetup/scripts/asetup.sh AthGeneration,23.6.11,notest --platform x86_64-centos7-gcc11-opt

shared libraries mapped at dump time:
  ...
CORE FILE ANALYSIS INFO
```

The container invocation is recorded verbatim from the payload process, not
reconstructed from the job description, so it is correct including the bind
mounts.

## Analysing the core file with gdb

You need a machine with CVMFS access. The release and the Python that produced
the core file are read straight from `/cvmfs`.

### 1. Unpack the log

```bash
tar xzf log.52094881._006285.job.log.tgz.1
cd tarball_PandaJob_7292947663_UNI-SIEGEN-HEP
cat core.28179.analysis.txt
```

Read `core.28179.gdb.txt` before going any further. If the answer is in the
backtraces the pilot already captured, you are done.

### 2. Enter a container of the same platform

This step is not optional. The payload's system libraries — `libc`,
`libpthread`, the dynamic loader — come from the container image and not from
the worker node, so a `gdb` running on the host resolves the system frames
against the wrong binaries and produces plausible-looking nonsense. The release
libraries on `/cvmfs` resolve correctly either way, which is what makes the
mistake easy to miss.

Use the platform from the `cmtConfig/platform` line:

```bash
export ATLAS_LOCAL_ROOT_BASE=/cvmfs/atlas.cern.ch/repo/ATLASLocalRootBase
source ${ATLAS_LOCAL_ROOT_BASE}/user/atlasLocalSetup.sh -c x86_64-centos7-gcc11-opt \
    -m /path/to/unpacked/log
```

`-m` binds the directory holding the core file into the container. Adjust it to
wherever you unpacked the tarball.

### 3. Set up the release

Use `homePackage` and `cmtConfig/platform` from the analysis file, or copy the
`release setup` line verbatim:

```bash
asetup AthGeneration,23.6.11 --platform x86_64-centos7-gcc11-opt
```

### 4. Unset the Python environment

```bash
unset PYTHONHOME PYTHONPATH
```

Do this after `asetup`, not before. `asetup` exports `PYTHONHOME` and
`PYTHONPATH` pointing at the release's Python; if `gdb` is linked against a
different `libpython`, it honours them, fails to find the `encodings` module and
aborts during start-up with:

```
Fatal Python error: init_fs_encoding: failed to get the Python codec of the filesystem encoding
ModuleNotFoundError: No module named 'encodings'
```

This refers to `gdb`'s own embedded interpreter, not to the payload's, and it
happens before `gdb` runs a single command. It is easy to misread as a payload
failure.

### 5. Open the core file

Copy the `to analyse` line from the analysis file:

```bash
gdb /cvmfs/atlas.cern.ch/repo/sw/software/23.6/sw/lcg/releases/Python/3.9.12-9a1bc/x86_64-centos7-gcc11-opt/bin/python3.9 core.28179
```

### 6. Useful commands

```
bt                      # backtrace of the crashing/dumped thread
thread apply all bt     # all threads - where a deadlock shows up
info threads            # thread overview
py-bt                   # Python backtrace: usually names the algorithm directly
py-list                 # source around the current Python frame
frame 5                 # select a frame
info locals             # locals in that frame
info sharedlibrary      # which libraries were mapped, and whether symbols loaded
```

For a looping transform, `py-bt` is normally the fastest route to an answer: it
gives the Python call stack, which for an athena job names the algorithm. If
`py-bt` is not recognised, the release `gdb` was not picked up — check
`which gdb` and repeat step 3.

Loading symbols for several hundred CVMFS libraries takes minutes. That is
normal and is why the pilot's own backtrace phase has a generous timeout.

## When there is no core file

`core.<pid>.analysis.txt` and `core.<pid>.gdb.txt` are written even when the
core file is not, so the backtraces are usually still available. Reasons a core
file may be absent, all logged under the `looping-dump` prefix:

- **The payload was too large.** The core file is kept in the log tarball so it
  can be analysed later, which means its size bounds the size of the log file.
  Above the configured limit (`looping_core_dump_max_size`, currently 2 GB
  resident) the dump is skipped and only the backtraces are kept.
- **No room on the worker node.** The pilot checks for free space before
  dumping.
- **`gdb` timed out or failed.** Whatever `gdb` produced up to that point is
  still in `core.<pid>.gdb.txt`, including which `gdb` was used and its version.
- **Core dumps disabled** for the queue (`looping_core_dump`).

In all of these cases `looping_snapshots.log` is still there, and it is often
more informative than a core file for deciding whether the payload was
genuinely looping: it shows whether CPU time was advancing between samples and
whether the stack was changing.

## Ask PanDA

Ask PanDA can perform the whole analysis for you. It reads the job log, locates
the core file and the analysis information, and interprets the backtraces using
an LLM, so you do not need to set up a container, a release or `gdb` yourself.
This is normally the fastest way to get an answer, and a good starting point
even if you intend to look at the core file by hand afterwards.

**This feature is not publicly available yet — it will be released soon.** In
the meantime, follow the manual procedure above.

## See also

- Looping job detection and the snapshot series
- Pilot error codes
- `pilot/util/loopingdumps.py` — the module that produces all of the above