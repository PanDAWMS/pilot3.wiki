# Pilot telemetry

Once per job, the pilot sends a structured telemetry record (the *pilot attributes*) to the PanDA server. The record holds all the time stamps the pilot records during the job, durations derived from them, file counters and a summary of the job's Rucio traces. It is much more detailed than the six-number `pilotTiming` field of the job update (see [Timing Measurements](Timing-Measurements)), which is sent as before and is not affected.

This page describes the contents of the record, when it is sent and to which endpoint. It reflects schema version 2. Earlier pilot versions sent schema version 1, which had no `traces` section and no stage-out counters. For jobs without a record, the PanDA server creates a much smaller one from `pilotTiming` (schema version 0). All versions are listed in [Schema versions](#schema-versions).

## Contents

- [When it is sent](#when-it-is-sent)
- [Endpoint](#endpoint)
- [Request body](#request-body)
- [General rules](#general-rules)
- [timestamps](#timestamps)
- [durations](#durations)
- [counters](#counters)
- [traces](#traces)
- [Size limit and truncation](#size-limit-and-truncation)
- [Example](#example)
- [Comparison with pilotTiming](#comparison-with-pilottiming)
- [Schema versions](#schema-versions)
  - [Schema version 0 (server backfill)](#schema-version-0-server-backfill)
  - [Keys per schema version](#keys-per-schema-version)

## When it is sent

The record is sent once per job, right after the final job update has been accepted by the server. This applies to finished, failed and holding jobs alike. In a multi-job pilot, each job sends its own record.

It is not sent when:

- the final job update was not accepted by the server (e.g. no valid response), or
- the pilot does not update the server itself (pilot option `-z` / `--noserverupdate`, where the job state is reported by other means).

A single attempt is made. If it fails, the failure is logged and nothing else happens: the record never affects the job, its state or its error codes.

When the pilot did not send a record, e.g. because it was killed, the PanDA server creates one from `pilotTiming` when the job is archived (see [Schema version 0](#schema-version-0-server-backfill)).

## Endpoint

| | |
|---|---|
| **Method** | `POST` |
| **URL** | `{PANDA_SERVER_URL}/api/v1/pilot/update_pilot_attributes` |
| **Body** | JSON, gzip-compressed (`Content-Encoding: gzip`) |
| **Authentication** | As for all other PanDA server calls: OIDC token if configured, otherwise X.509 |

A successful call returns the standard API response:

```json
{"success": true, "message": "Inserted pilot attributes.", "data": null}
```

The server stores one record per job. A second record for the same job is rejected:

```json
{"success": false, "message": "Pilot attributes for PandaID=7378803325 were already inserted and cannot be updated.", "data": null}
```

## Request body

| Key | Type | Description |
|---|---|---|
| `job_id` | integer | PanDA ID of the job |
| `pilot_version` | string | Pilot version, e.g. `3.14.5.9` |
| `pilot_attributes` | object | The telemetry record (see below) |

The `pilot_attributes` object:

| Key | Type | Description |
|---|---|---|
| `schema_version` | integer | Version of the record layout. Currently `2`. Version `0` is reserved for records created by the PanDA server (see [Schema versions](#schema-versions)) |
| `timestamps` | object | Time stamps recorded by the pilot, see [timestamps](#timestamps) |
| `durations` | object | Durations derived from the time stamps, see [durations](#durations) |
| `counters` | object | File counters, see [counters](#counters) |
| `traces` | object | Summary of the job's Rucio traces, see [traces](#traces) |
| `truncated` | list of strings | Only present if the size limit was hit: the sections that were dropped, see [Size limit and truncation](#size-limit-and-truncation) |

## General rules

These rules apply to the records sent by the pilot (schema version 1 and later). Records backfilled by the PanDA server (schema version 0) follow the `pilotTiming` conventions instead, see [Schema version 0](#schema-version-0-server-backfill).

- All time stamps are integer Unix epoch seconds (UTC), and all durations are integer seconds.
- A value that was not measured is **omitted**, never reported as 0. A reported 0 is a real measurement (typically an operation that took less than a second).
- A duration can be **negative**. This is kept on purpose, since it points to a timing problem (e.g. clock issues or time stamps recorded out of order).
- A section with nothing to report is present but empty (`{}`). A section that is missing altogether either failed to be assembled or was dropped because of the size limit (in which case it is listed in `truncated`).
- Only the keys listed on this page are sent. New keys may be added in later pilot versions, so readers should ignore keys they do not recognise.

## timestamps

Each key is the name of the corresponding pilot timing constant without the leading `PILOT_`, in lower case (e.g. `PILOT_PRE_STAGEIN` becomes `pre_stagein`).

| Key | Recorded when |
|---|---|
| `start_time` | The pilot started |
| `multijob_start_time` | Start of the current job cycle. Same as `start_time` for the first job; in a multi-job pilot, reset at the start of each new job cycle |
| `kill_signal` | The pilot received a kill signal (most recent one). Only present if a signal was received before the record was sent |
| `pre_getjob` | Before the job request to the server |
| `post_getjob` | After the job definition was received |
| `pre_stagein` | Before stage-in |
| `post_stagein` | After stage-in |
| `pre_setup` | Before the payload setup |
| `post_pilot_setup` | After the payload setup, as measured by the pilot |
| `post_setup` | End of the payload setup. Initially the same as `post_pilot_setup`, but replaced after the payload has finished by the setup end time found at the start of the payload stdout, if present (so it may include setup done inside the payload) |
| `pre_remoteio` | Before the remote i/o verification (ATLAS; only when the verification runs) |
| `post_remoteio` | After the remote i/o verification (ATLAS; only when the verification runs) |
| `pre_payload` | Before the payload execution |
| `post_payload` | After the payload execution |
| `pre_stageout` | Before stage-out |
| `pre_log_tar` | Before the log tarball is created (during stage-out) |
| `post_log_tar` | After the log tarball was created |
| `post_stageout` | After stage-out, including the log transfer |
| `pre_final_update` | Before the final job update |
| `post_final_update` | After the final job update |

The time the pilot ends is not included, since the record is sent before the pilot ends.

## durations

Each duration is simply the difference between two of the time stamps above (end minus start), computed from the integer time stamps. It is omitted if either time stamp is missing. No corrections are applied.

| Key | Computed as | Notes |
|---|---|---|
| `getjob` | `post_getjob - pre_getjob` | Job request to the server |
| `initial_setup` | `pre_getjob - multijob_start_time` | Pilot start (or start of the job cycle) until the job request |
| `stagein` | `post_stagein - pre_stagein` | |
| `setup` | `post_setup - pre_setup` | May include setup done inside the payload (see `post_setup`) |
| `setup_pilot` | `post_pilot_setup - pre_setup` | Setup time as measured by the pilot only |
| `remoteio` | `post_remoteio - pre_remoteio` | ATLAS; overlaps with `setup` |
| `payload` | `post_payload - pre_payload` | |
| `stageout` | `post_stageout - pre_stageout` | Includes log tarball creation and log transfer |
| `log_tar` | `post_log_tar - pre_log_tar` | Overlaps with `stageout` |
| `final_update` | `post_final_update - pre_final_update` | Duration of the final job update |
| `time_to_payload_start` | `pre_payload - post_getjob` | From receiving the job to starting the payload |
| `lsetup` | measured directly | ATLAS: time spent in the `lsetup` step of the remote i/o verification. Only present when measured |

## counters

| Key | Type | Description |
|---|---|---|
| `n_input_files` | integer | Number of input files |
| `input_bytes` | integer | Total size of the input files in bytes (files of unknown size count as 0) |
| `input_status` | object | Number of input files per transfer status, e.g. `{"transferred": 10, "remote_io": 2}`. Files whose status was never set are counted under `unset` |
| `n_output_files` | integer | Number of output files (log files not included) |
| `output_bytes` | integer | Total size of the output files in bytes (log files not included) |
| `n_altstaged` | integer | Number of output and log files transferred with the alternative stage-out |
| `n_stageout_retried` | integer | Number of output and log files that needed more than one upload attempt. Attempts are counted by the rucio copytool, also in middleware containers. A file that failed its attempts and was then transferred with the alternative stage-out is counted here as well as in `n_altstaged` |
| `stageout_attempts_max` | integer | Number of upload attempts allowed per file (pilot option `--stageout-attempts`, default 2) |

Typical input status values are `transferred`, `remote_io` (direct access), `no_transfer` and `failed`.

With `n_stageout_retried > 0`, a finished job had stage-out problems that a retry solved, and a failed job ran out of attempts. The reasons of the failed attempts are in [traces](#traces).

## traces

A summary of the Rucio traces of the job, taken from the job's background trace sender just before the final job update (see [Rucio Traces](Rucio-Traces)). The section is empty (`{}`) if the job had no background trace sender, e.g. in the HPC workflow, which sends every trace at once and does not count them.

| Key | Type | Description |
|---|---|---|
| `sent` | integer | Traces accepted by the trace server |
| `failed` | integer | Traces in requests that failed |
| `abandoned` | integer | Traces not sent, or not confirmed, when the final update was due |
| `invalid` | integer | Traces dropped because they could not be verified |
| `requests` | integer | Requests sent to the trace server |
| `parallel` | integer | Requests sent at the same time while sending was healthy (`PARALLEL_TRACES` in the queue catchall, default 1) |
| `degraded` | boolean | `true` if a request failed or was slow, after which one request at a time was sent |
| `sending_time` | integer | Total time of the requests, in seconds |
| `final_wait` | integer | Time spent waiting for the remaining traces before the final update, in seconds |
| `request_errors` | object | Number of failed requests per error code: the HTTP status code (e.g. `{"502": 3}`), or `1` when the reply had none (e.g. a time-out). Only present if a request failed |
| `states` | object | Number of traces per event type and client state, e.g. `{"get_sm": {"DONE": 10, "STAGEIN_ATTEMPT_FAILED": 1}, "put_sm": {"DONE": 2}}`. Only present if there were traces |
| `reasons` | list of objects | The most frequent combinations of event type, client state and reason, for the traces whose reason is not OK, most frequent first. At most 10 entries, each `{"event", "state", "reason", "count"}`, with the reason shortened to 100 characters. Only present if there is such a trace |
| `n_reasons` | integer | Number of distinct combinations in `reasons`. Larger than the number of entries when more than 10 were found |

Traces that did not reach the trace server (*lost* traces, reported as `rucioTracesLost` in the pilot log) are `failed` plus `abandoned`.

The client states `STAGEIN_ATTEMPT_FAILED` and `STAGEOUT_ATTEMPT_FAILED` mark failed transfer attempts that were followed by another attempt: retries inside the Rucio download client for stage-in, and the pilot's own upload attempts (`--stageout-attempts`) for stage-out. The outcome of the last attempt is the state of the file's own trace (e.g. `DONE`).

## Size limit and truncation

The uncompressed JSON of the `pilot_attributes` object is limited to 64 kB (65536 bytes). `job_id` and `pilot_version` do not count. The server checks the same limit after decompressing the request.

In practice a record is below 2 kB, plus at most a few kB for the trace reasons. If the limit were exceeded, the pilot would drop sections in this order until the record fits, listing each dropped section in `truncated`:

1. `traces`
2. `counters`
3. `durations`

The time stamps are never dropped. If the record is still too large without traces, counters and durations, it is not sent at all.

Example of a truncated record: `{"schema_version": 2, "timestamps": {...}, "truncated": ["traces", "counters", "durations"]}`

## Example

Request body sent for a finished single-job pilot on a grid queue (schema version 1, pilot 3.14.5.9). Schema version 2 adds the stage-out counters and the `traces` section, shown in the next example:

```json
{
  "job_id": 7340921179,
  "pilot_version": "3.14.5.9",
  "pilot_attributes": {
    "schema_version": 1,
    "timestamps": {
      "start_time": 1790697739,
      "multijob_start_time": 1790697739,
      "pre_getjob": 1790697770,
      "post_getjob": 1790697770,
      "pre_setup": 1790697791,
      "post_setup": 1790697804,
      "post_pilot_setup": 1790697798,
      "pre_stagein": 1790697770,
      "post_stagein": 1790697783,
      "pre_remoteio": 1790697791,
      "post_remoteio": 1790697791,
      "pre_payload": 1790697798,
      "post_payload": 1790697891,
      "pre_stageout": 1790697895,
      "post_stageout": 1790697911,
      "pre_log_tar": 1790697903,
      "post_log_tar": 1790697903,
      "pre_final_update": 1790697912,
      "post_final_update": 1790697912
    },
    "durations": {
      "getjob": 0,
      "initial_setup": 31,
      "setup": 13,
      "setup_pilot": 7,
      "remoteio": 0,
      "stagein": 13,
      "payload": 93,
      "stageout": 16,
      "log_tar": 0,
      "final_update": 0,
      "time_to_payload_start": 28
    },
    "counters": {
      "n_input_files": 1,
      "input_bytes": 94834717,
      "input_status": {"transferred": 1},
      "n_output_files": 1,
      "output_bytes": 1114318,
      "n_altstaged": 0
    }
  }
}
```

A few things this example shows:

- Stage-in runs before the payload setup (`pre_stagein` < `pre_setup`).
- `setup` (13 s) is longer than `setup_pilot` (7 s). This is because `post_setup` was replaced by the setup end time found in the payload stdout, which includes setup done inside the payload.
- `kill_signal` and `lsetup` are absent, since there was no kill signal and no `lsetup` time was measured.

The parts added in schema version 2, for a job whose single output file was staged out at the second attempt (illustrative values):

```json
    "counters": {
      "n_input_files": 1,
      "input_bytes": 94834717,
      "input_status": {"transferred": 1},
      "n_output_files": 1,
      "output_bytes": 1114318,
      "n_altstaged": 0,
      "n_stageout_retried": 1,
      "stageout_attempts_max": 2
    },
    "traces": {
      "sent": 4,
      "failed": 0,
      "abandoned": 0,
      "invalid": 0,
      "requests": 2,
      "parallel": 1,
      "degraded": false,
      "sending_time": 1,
      "final_wait": 0,
      "states": {
        "get_sm": {"DONE": 1},
        "put_sm": {"STAGEOUT_ATTEMPT_FAILED": 1, "DONE": 1},
        "put_sm_logs": {"DONE": 1}
      },
      "reasons": [
        {"event": "put_sm", "state": "STAGEOUT_ATTEMPT_FAILED",
         "reason": "Error on XrdCl::CopyProcess::Run(): [ERROR] Server responded with an error: [3012] Internal timeo...",
         "count": 1}
      ],
      "n_reasons": 1
    }
```

## Comparison with pilotTiming

The `pilotTiming` field of the final job update is unchanged. Its values can be approximately reproduced from the telemetry durations. Small differences are possible, since `pilotTiming` is computed from the unrounded time stamps.

| pilotTiming field | Telemetry equivalent |
|---|---|
| time_getjob | `getjob` |
| time_stagein | `stagein + remoteio` |
| time_payload | `payload` |
| time_stageout | `stageout` |
| time_initial_setup | `initial_setup` |
| time_payload_setup | `setup - remoteio` |

In `pilotTiming`, the remote i/o verification time is moved from the setup time to the stage-in time. The telemetry durations are raw intervals without this correction. For example, job 7378803325 had `setup` = 53, `stagein` = 3 and `remoteio` = 31 in the telemetry, and `time_payload_setup` = 22 and `time_stagein` = 34 in `pilotTiming`.

There are two more differences (see [Timing Measurements](Timing-Measurements)):

| | pilotTiming | Telemetry |
|---|---|---|
| Value not measured | Reported as 0 | Omitted |
| Negative interval | Reported as a positive number | Kept negative |

The records backfilled by the PanDA server (schema version 0) contain the `pilotTiming` values, so their `setup` and `stagein` must not be compared directly with those of schema version 1 and later.

## Schema versions

`schema_version` identifies the layout and the meaning of the record, and must be checked before records are compared. Readers should ignore keys they do not recognise.

Version 0 is reserved for the records created by the PanDA server. The versions sent by the pilot start at 1. When a key is added, removed or changes meaning, the pilot increases the version, and the change is added to the tables below.

| Version | Created by | Introduced in | Changes |
|---|---|---|---|
| 0 | PanDA server | November 2026 | Backfilled record for jobs without a pilot record, derived from `pilotTiming`. `source` and six `durations` only (see [below](#schema-version-0-server-backfill)) |
| 1 | Pilot | v 3.14.5 | First version: `timestamps`, `durations`, `counters` |
| 2 | Pilot | v 3.15.1 | `counters`: `n_stageout_retried` and `stageout_attempts_max` added. New `traces` section. `traces` is the first section dropped when the size limit is hit |

### Schema version 0 (server backfill)

When a job is archived without a pilot telemetry record, the PanDA server creates one from the `pilotTiming` field of the final job update (see [Timing Measurements](Timing-Measurements)). This covers e.g. jobs whose pilot was killed before the record was sent, and jobs at NorduGrid (NDGF) sites.

- `pilot_version` is taken from the `pilotID` of the job.
- `source` is `"panda_server_backfill"`.
- `durations` holds the six `pilotTiming` values. There are no `timestamps`, `counters` or `traces`.

| Duration | pilotTiming field | Differences from the same key in schema version 1 and later |
|---|---|---|
| `getjob` | `time_getjob` | |
| `stagein` | `time_stagein` | Includes the remote i/o verification time (`stagein + remoteio` in schema version 1) |
| `payload` | `time_payload` | |
| `stageout` | `time_stageout` | |
| `initial_setup` | `time_initial_setup` | |
| `setup` | `time_payload_setup` | Excludes the remote i/o verification time (`setup - remoteio` in schema version 1) |

For all six durations, 0 can also mean that the value was not measured, and a negative interval is reported as a positive number. The general rules for schema version 1 and later do not apply.

Example (job 7402953282, pilot 3.14.5.13):

```json
{"schema_version": 0, "source": "panda_server_backfill",
 "durations": {"getjob": 0, "stagein": 0, "payload": 36146, "stageout": 7, "initial_setup": 7, "setup": 15}}
```

### Keys per schema version

✓ present (when measured), — not present. For schema version 0, see the differences above.

| Section | Key | 0 | 1 | 2 | Notes |
|---|---|:-:|:-:|:-:|---|
| | `schema_version` | ✓ | ✓ | ✓ | |
| | `source` | ✓ | — | — | `"panda_server_backfill"` |
| | `truncated` | — | ✓ | ✓ | Only present if the size limit was hit. Dropped sections: v1 `counters`, `durations`; v2 also `traces` (first) |
| `timestamps` | all keys | — | ✓ | ✓ | Same keys in v1 and v2 |
| `durations` | `getjob` | ✓ | ✓ | ✓ | |
| `durations` | `initial_setup` | ✓ | ✓ | ✓ | |
| `durations` | `stagein` | ✓ | ✓ | ✓ | v0 includes the remote i/o verification time |
| `durations` | `setup` | ✓ | ✓ | ✓ | v0 excludes the remote i/o verification time |
| `durations` | `setup_pilot` | — | ✓ | ✓ | |
| `durations` | `remoteio` | — | ✓ | ✓ | |
| `durations` | `payload` | ✓ | ✓ | ✓ | |
| `durations` | `stageout` | ✓ | ✓ | ✓ | |
| `durations` | `log_tar` | — | ✓ | ✓ | |
| `durations` | `final_update` | — | ✓ | ✓ | |
| `durations` | `time_to_payload_start` | — | ✓ | ✓ | |
| `durations` | `lsetup` | — | ✓ | ✓ | |
| `counters` | `n_input_files` | — | ✓ | ✓ | |
| `counters` | `input_bytes` | — | ✓ | ✓ | |
| `counters` | `input_status` | — | ✓ | ✓ | |
| `counters` | `n_output_files` | — | ✓ | ✓ | |
| `counters` | `output_bytes` | — | ✓ | ✓ | |
| `counters` | `n_altstaged` | — | ✓ | ✓ | |
| `counters` | `n_stageout_retried` | — | — | ✓ | |
| `counters` | `stageout_attempts_max` | — | — | ✓ | |
| `traces` | all keys | — | — | ✓ | See [traces](#traces) |
