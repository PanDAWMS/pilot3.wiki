# Pilot Timing

The pilot sends a timing string to the server during the final job update (finished or failed job), with the following condensed format:

```
pilotTiming = time_getjob|time_stagein|time_payload|time_stageout|time_initial_setup|time_payload_setup
```

All values are integer seconds. A much more detailed record of the job timing, with all the time stamps the pilot records, is sent separately once per job as the [Pilot telemetry](Pilot-telemetry). The `pilotTiming` field is not affected by it and is still sent as before.

| Field | Measured from → to | Description |
|---|---|---|
| `time_getjob` | `pre_getjob` → `post_getjob` | Time for the getJob operation (the job request to the server) |
| `time_stagein` | `pre_stagein` → `post_stagein`, plus the remote i/o verification time | Time for the entire stage-in, including the replica lookup. The pilot cannot measure the time for direct i/o, since this is handled by the transform. Includes the remote i/o verification (see [Remote i/o correction](#remote-io-correction)) |
| `time_payload` | `pre_payload` → `post_payload` | Time for the payload execution, including any pre- or post-processing |
| `time_stageout` | `pre_stageout` → `post_stageout` | Time for the entire stage-out, including the log tarball creation and the log transfer |
| `time_initial_setup` | `multijob_start_time` → `pre_getjob` | Time from pilot start until the getJob operation. In a multi-job pilot, measured from the start of the current job cycle. During this time the pilot downloads the queue data, checks the proxy lifetime, etc. |
| `time_payload_setup` | `pre_setup` → `post_setup`, minus the remote i/o verification time | Time for the payload setup. If a `%H:%M:%S %Y/%m/%d` time/date string is present at the beginning of payload.stdout, the pilot uses it as the end of the setup once the payload has finished, so the value may include setup done inside the payload. Excludes the remote i/o verification (see [Remote i/o correction](#remote-io-correction)) |

The time stamp names are those used in the [Pilot telemetry](Pilot-telemetry#timestamps).

## How the values are computed

- Each value is the difference between two time stamps, computed from the unrounded time stamps and truncated to an integer.
- A value that could not be measured (a time stamp is missing, e.g. because the pilot was killed) is reported as **0**. A 0 can therefore mean either that the operation took less than a second, or that it was not measured. The pilot telemetry instead omits values that were not measured.
- A negative difference (e.g. caused by time stamps recorded out of order) is reported as a positive number. The pilot telemetry keeps the sign.

### Remote i/o correction

From pilot version 3.9.2, in the case of remote i/o verification, the time to complete the verification is subtracted from the setup time and added to the stage-in time. Prior to this version, it was included in the setup time.

Example (job 7378803325): the raw intervals were setup = 53 s, stage-in = 3 s and remote i/o verification = 31 s, so `pilotTiming` reported `time_payload_setup` = 22 s and `time_stagein` = 34 s.

### Older pilot versions

Pilot versions up to at least June 2022 reported `time_total_setup` (`time_initial_setup` + `time_payload_setup`) as the last field. Current pilot versions report `time_payload_setup` only.

## Use in backfilled telemetry

For jobs without a pilot telemetry record, the PanDA server creates one from `pilotTiming` when the job is archived (schema version 0, see [Pilot telemetry](Pilot-telemetry#schema-version-0-server-backfill)). Its durations are the `pilotTiming` values described on this page, including the remote i/o correction and the 0 for values that were not measured.

# CPU Consumption

The Pilot reports CPU timing information on every server update. The measurements (system+user time for all child processes) are done during running approximately once a minute (using /proc/pid/stat) and a final measurement done immediately after the payload has finished (using os.times()).

Given an initial t0, user+system time is calculated like so:

* t1 = os.times()
* user_time = t1[2] - t0[2]
* system_time = t1[3] - t0[3]

The instant CPU timing calculation extracts the system+user time from /proc/pid/stat for a given pid (using os.sysconf_names['SC_CLK_TCK'] for conversion) and loops over all child process stat files.