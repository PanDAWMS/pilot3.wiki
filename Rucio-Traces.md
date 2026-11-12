> **Note:** this page is VO specific / users of Rucio

The pilot sends a **Rucio trace** for every file it reads or writes: one per stage-in and stage-out transfer, one per input file read with direct access (remote I/O), and one per failed download attempt. A trace tells Rucio which file was accessed, where, when, by which job, and with what result. Rucio uses traces to keep track of how data are used.

Traces are sent to the Rucio trace server, which accepts a list of traces in one request (since Rucio 37). Sending them one at a time costs one request per file, and a slow or failing trace server then delays the job. In one production user job with 200 remote input files, 41 trace requests failed with 502 Bad Gateway after about a minute each, which delayed the payload start by about half an hour.

The pilot therefore sends traces in the background, so that sending never delays the payload, and puts several traces in one request. This page describes how that works, the two ways of grouping traces into requests and how to choose between them, how to read the result in the pilot log, and the fields of a trace.

## Contents

- [How traces are sent](#how-traces-are-sent)
  - [Alternative 1: hold traces (default)](#alternative-1-hold-traces-default)
  - [Alternative 2: send at once](#alternative-2-send-at-once)
  - [Examples from production jobs](#examples-from-production-jobs)
- [Configuration](#configuration)
- [Reading the log](#reading-the-log)
- [Trace report fields](#trace-report-fields)

## How traces are sent

Each job has a background **trace sender**, created by stage-in or stage-out. Copytools hand their traces to it, and a worker thread sends them, so that sending never delays the payload.

- Every request is a JSON **list** of traces, at most `trace_batch_size` (100) per request. A single trace is a one-element list.
- Up to `PARALLEL_TRACES=<n>` requests are sent at the same time (queue catchall field, default 1, capped by `trace_max_parallel`).
- Before the final server update, the remaining traces are sent (at most `trace_final_wait` seconds, or `trace_timeout` seconds once sending is degraded), and the job's trace report is logged.

The counts of the trace report are also sent to the PanDA server with the pilot telemetry, see [Telemetry](Telemetry).

What differs between the two alternatives below is **when** the waiting traces are sent.

### Alternative 1: hold traces (default)

Setting: `trace_batch_wait: 300`.

A trace is held for at most `trace_batch_wait` seconds so that more traces can join it. The waiting traces are sent when the first of these happens:

| Trigger | Log reason |
|---|---|
| The oldest waiting trace has waited `trace_batch_wait` seconds | `held for N s` |
| Enough traces are waiting to fill a round of requests (`trace_batch_size` × the number of parallel requests) | `requests full` |
| The job's traces are finished, before the final update | `end of job` |

The hold time counts from the oldest waiting trace, so no trace waits longer than `trace_batch_wait` seconds (plus the time to send the requests in front of it).

**Gains:**
- Bulk requests for every job type, including copy-to-scratch jobs whose copytool downloads one file at a time.
- Fewer requests to the trace server: typically one or two for stage-in and one for stage-out.

**Costs:**
- Traces reach Rucio up to `trace_batch_wait` seconds later. The trace timestamps are not affected.
- Traces held when the job ends abnormally can be lost:
  - If graceful stop is set before the final update, the pilot does not wait, and held traces are counted as **abandoned**. They appear in the trace report and in `rucioTracesLost`.
  - If the pilot is killed outright, held traces are lost without being counted.
  - In both cases, at most the traces of the last `trace_batch_wait` seconds are at risk.

### Alternative 2: send at once

Setting: `trace_batch_wait: 0`.

Every trace is sent as soon as it is queued. This is the behaviour of pilot versions before `trace_batch_wait` was added.

A request then carries several traces only when they were queued together, or piled up while a request was in flight:

- remote I/O (direct access): the traces of all remote files are queued together after the payload;
- middleware containers: the stage-in or stage-out traces are read from the spool file and queued together;
- a failed download attempt: the attempt traces and the file's own trace are queued together;
- a backlog behind a slow request.

Copy-to-scratch jobs whose copytool downloads one file at a time get **one request per trace**: each download takes seconds, while a request takes well under a second, so only one trace is ever waiting.

**Gains:** traces reach Rucio as soon as possible, and nothing is held when the job ends abnormally.

**Costs:** one request per file for most production jobs.

### Examples from production jobs

All three jobs ran on MWT2_TEST. The first two ran with a pilot that sends at once (alternative 2), the third with a pilot that holds traces for 300 s (alternative 1).

| Job | Traces | Requests, sent at once | Requests, held for 300 s |
|---|---|---|---|
| 7381062698 (pile-up, 11 input files) | 11 stage-in + 2 stage-out | 13 (measured) | 2 (worked out) |
| 7386436637 (pile-up reco, 10 input files) | 10 stage-in + 2 stage-out | 12 (measured) | 2 (worked out) |
| 7389762158 (pile-up reco, 10 input files) | 10 stage-in + 3 stage-out | — | 2 (measured) |

The worked-out numbers come from the times the traces were queued in the pilot logs. In job 7389762158, stage-in took 84 s, so its 10 stage-in traces were sent in one request 300 s after the first one, and the 3 stage-out traces in one request at the end of the job.

A hold time shorter than stage-in splits the stage-in traces. With the earlier test value of 60 s, job 7388118915 sent its 2 stage-in traces in 2 requests: downloading and checksumming its second, 22.6 GB, input file took 81 s.

## Configuration

All settings are in the `[Rucio]` section of `pilot/util/default.cfg`:

| Setting | Default | Meaning |
|---|---|---|
| `trace_batch_wait` | 300 | Maximum time (s) a trace is held for more traces; 0 sends at once (alternative 2). A negative or non-numeric value gives the default |
| `trace_batch_size` | 100 | Maximum number of traces per request |
| `trace_max_parallel` | 2 | Cap for `PARALLEL_TRACES` |
| `trace_timeout` | 30 | Request time-out (s) |
| `trace_slow_threshold` | 20 | A slower request makes the sender send one request at a time |
| `trace_final_wait` | 600 | Maximum wait (s) for the remaining traces before the final update |

To change a setting:
- edit `default.cfg` in the pilot tarball; or
- point `HARVESTER_PILOT_CONFIG` at a complete copy of the config file. The copy replaces `default.cfg`, it is not merged with it.

There is no per-queue switch for `trace_batch_wait`. Per queue, only the number of parallel requests (`PARALLEL_TRACES` in the catchall field) can be set.

`PILOT_USE_RUCIO_TRACES=False` turns all traces off. The HPC workflow has no background sender and sends every trace at once, whatever `trace_batch_wait` is.

## Reading the log

When the sender is created, the log says which alternative is used:

```
created background trace sender for job 7389762158 (1 trace request(s) at a time, traces held for at most 300 s)
created background trace sender for job 7389762158 (1 trace request(s) at a time, traces sent at once)
```

With holding, each round of requests is logged with its reason:

```
queued 1 trace(s) for sending in the background (1 waiting, job 7389762158)
queued 1 trace(s) for sending in the background (2 waiting, job 7389762158)
…
sending 10 trace(s) in 1 request(s) (held for 300 s)
…
sending 3 trace(s) in 1 request(s) (end of job)
```

The trace report at the end of the job shows the result. Bulk sending happened when there are fewer requests than sent traces:

```
*** rucio traces of job 7389762158: sent=13, failed=0, abandoned=0, invalid=0, time=… s
*** requests: 2 (up to 1 at a time, not degraded), time sending: … s, final wait: … s
```

## Trace report fields

Each trace is a JSON object with the following fields. All time stamps are Unix epoch seconds (UTC).

Every trace carries the time stamps of its own file, or of its own failed transfer attempt. Older pilot versions set `timeStart`, `relativeStart`, `transferStart` and `validateStart` once per stage-in or stage-out, so these were the same in all traces of a job, and a duration computed from them included the transfers of all the files before it.

| Field name | Type | Meaning |
|---|---|---|
| appid | String | PanDA job id |
| catStart | Float | Start time of this file's transfer (the same as transferStart). Originally the time Rucio was queried for replica information, which the Rucio copytool now does as part of the transfer |
| clientState | String | State at the time the trace is sent; e.g. INIT_REPORT, STAGEIN_FAILED, NO_REPLICA, STAGEIN_NOTALLOWED, STAGEIN_ATTEMPT_FAILED, STAGEOUT_ATTEMPT_FAILED, DONE |
| dataset | String | Dataset name (prodDBlock from job definition - or destinationDblock) |
| duid | | Currently not set by the Pilot |
| eventType | String | Type of trace; currently the following event types are sent by the pilot (ordered by frequency; in the case of user jobs, an _a is added to the type):<br>• **get_sm_a**: stage-in inputs for user analysis jobs<br>• **get_sm**: stage-in inputs for non-analysis jobs<br>• **put_sm**: stage-out outputs for non-analysis jobs<br>• **get_es**: stage-in inputs for eventservice jobs<br>• **download**: EXPLANATION MISSING<br>• **put_sm_logs**: stage-out logs for non-analysis jobs<br>• **put_sm_a**: stage-out outputs for analysis jobs<br>• **put_sm_logs_a**: stage-out logs for analysis jobs<br>• **upload**: EXPLANATION MISSING<br>• **put_es**: stage-out outputs for eventservice jobs<br>• **put_sm_logs_os**: stage-out logs to objectstore |
| eventVersion | String | Pilot version |
| filename | String | The local file name (LFN) |
| filesize | Integer | The file size |
| guid | String | A unique file identifier. The guid sent with the traces has the '-' signs removed |
| hostname | String | Host name as returned by `socket.gethostbyaddr(socket.gethostname())[0]` |
| ip | String | IP number of the local host |
| localSite | String | Local site name as defined by the RUCIO_LOCAL_SITE_ID environmental variable. If this is not set, then use the DDM endpoint |
| pq | String | PanDA site name |
| protocol | String | Name of copy tool used by the Pilot; e.g. xrdcp |
| relativeStart | Float | Start time of this file's transfer, or of the failed attempt. Currently the same time stamp as transferStart |
| remoteSite | String | DDM endpoint |
| scope | String | Replica scope |
| stateReason | String | Error message or explanation; e.g. BAD_COPYTOOL, OK, 'skip stagein file' |
| suspicious | String | Currently not being reported by the pilot (always set to '0') |
| taskid | String | PanDA task ID |
| timeEnd | Float | Time stamp when transfer or replica lookup, etc has been finished/failed by the pilot. For a transfer, this includes the checksum verification |
| timeStart | Float | Start time of the trace: the start of this file's transfer, or of the failed attempt. For traces without a transfer by the pilot (e.g. direct access, or no replica found), the start of stage-in |
| transferStart | Float | Start time of this file's transfer, or of the failed attempt. Currently the same time stamp as relativeStart |
| url | String | TURL in case of direct access for a given replica |
| usr | String | The hash of the user DN (usrdn field); `hashlib.md5(job.prodUserID).hexdigest()` |
| usrdn | String | The distinguished name of the user (DN) |
| uuid | String | The hash of the JobDefinitionID (from the job definition) |
| validateStart | Float | Time stamp when the Pilot starts to verify this file's checksum during stage-in and stage-out. Empty (null) if the Pilot does not verify the checksum itself (e.g. gfal-copy verifies it during the copy) and for failed transfer attempts. For direct access, the time the file sizes were compared with the replica information |
| version | String | Currently not used by the Pilot |
