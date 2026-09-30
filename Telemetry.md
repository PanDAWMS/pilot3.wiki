# Pilot telemetry

Once per job, the pilot sends a structured telemetry record (the *pilot attributes*) to the PanDA server. The record holds all the time stamps the pilot records during the job, durations derived from them, and a few file counters. It is much more detailed than the six-number `pilotTiming` field of the job update (see [Timing Measurements](Timing-measurements)), which is sent as before and is not affected.

This page describes the contents of the record, when it is sent and to which endpoint. It reflects pilot 3.14.5.9 and schema version 1.

## Contents

- [When it is sent](#when-it-is-sent)
- [Endpoint](#endpoint)
- [Request body](#request-body)
- [General rules](#general-rules)
- [timestamps](#timestamps)
- [durations](#durations)
- [counters](#counters)
- [Size limit and truncation](#size-limit-and-truncation)
- [Example](#example)
- [Comparison with pilotTiming](#comparison-with-pilottiming)

## When it is sent

The record is sent once per job, right after the final job update has been accepted by the server. This applies to finished, failed and holding jobs alike. In a multi-job pilot, each job sends its own record.

It is not sent when:

- the final job update was not accepted by the server (e.g. no valid response), or
- the pilot does not update the server itself (pilot option `-z` / `--noserverupdate`, where the job state is reported by other means).

A single attempt is made. If it fails, the failure is logged and nothing else happens: the record never affects the job, its state or its error codes.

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

## Request body

| Key | Type | Description |
|---|---|---|
| `job_id` | integer | PanDA ID of the job |
| `pilot_version` | string | Pilot version, e.g. `3.14.5.9` |
| `pilot_attributes` | object | The telemetry record (see below) |

The `pilot_attributes` object:

| Key | Type | Description |
|---|---|---|
| `schema_version` | integer | Version of the record layout. Currently `1` |
| `timestamps` | object | Time stamps recorded by the pilot, see [timestamps](#timestamps) |
| `durations` | object | Durations derived from the time stamps, see [durations](#durations) |
| `counters` | object | File counters, see [counters](#counters) |
| `truncated` | list of strings | Only present if the size limit was hit: the sections that were dropped, see [Size limit and truncation](#size-limit-and-truncation) |

## General rules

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

Typical input status values are `transferred`, `remote_io` (direct access), `no_transfer` and `failed`.

## Size limit and truncation

The uncompressed JSON of the `pilot_attributes` object is limited to 64 kB (65536 bytes). `job_id` and `pilot_version` do not count. The server checks the same limit after decompressing the request.

In practice a record is well below 2 kB. If the limit were exceeded, the pilot would drop sections in this order until the record fits, listing each dropped section in `truncated`:

1. `counters`
2. `durations`

The time stamps are never dropped. If the record is still too large without counters and durations, it is not sent at all.

Example of a truncated record: `{"schema_version": 1, "timestamps": {...}, "truncated": ["counters", "durations"]}`

## Example

Request body sent for a finished single-job pilot on a grid queue:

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

In `pilotTiming`, the remote i/o verification time is moved from the setup time to the stage-in time. The telemetry durations are raw intervals without this correction.