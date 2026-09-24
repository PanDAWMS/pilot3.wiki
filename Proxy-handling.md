# Proxy handling in Pilot 3

This page describes which X.509 proxies the pilot handles, where they come from, what uses them, and how they are verified, renewed and cleaned up. It reflects pilot 3.14.5 (`pilot3-rc`) and the ATLAS user plugin (`pilot/user/atlas`). Other experiment plugins implement the same interface hooks but do not download job proxies.

Mid-job renewal of job proxies was added so that user jobs can run longer than the lifetime of the proxies downloaded at job start (96 hours).

## Contents

- [The three proxies](#the-three-proxies)
- [Where the downloads come from](#where-the-downloads-come-from)
- [Pilot proxy](#pilot-proxy)
- [Payload proxy](#payload-proxy)
- [Unified dispatch user proxy](#unified-dispatch-user-proxy)
- [Renewal of job proxies](#renewal-of-job-proxies)
- [Visibility inside the payload container](#visibility-inside-the-payload-container)
- [Derived copies](#derived-copies)
- [Cleanup and security](#cleanup-and-security)
- [Configuration](#configuration)
- [Error codes](#error-codes)
- [Testing the renewal](#testing-the-renewal)
- [Known limitations and open items](#known-limitations-and-open-items)

## The three proxies

| | Pilot proxy | Payload proxy | Unified dispatch user proxy |
|---|---|---|---|
| **Environment / state** | `X509_USER_PROXY` | payload proxy path in the pilot cache | `X509_UNIFIED_DISPATCH` |
| **Initial origin** | Provided at pilot start by Harvester / the batch system (outside the pilot) | Downloaded by the pilot at job validation | Downloaded by the pilot at job validation |
| **Download URL** | Renewal only: `{PANDA_SERVER_URL}/api/v1/creds/get_proxy?role=atlas:/atlas/Role=production` | `{PANDA_SERVER_URL}/api/v1/creds/get_proxy?role=atlas&dn=atlpilo2` | `{PANDA_SERVER_URL}/api/v1/creds/get_proxy?role=atlas&dn=atlpilo2` |
| **Legacy fallback URL** | `{PANDA_SERVER_URL}/server/panda/getProxy` | `{PANDA_SERVER_URL}/server/panda/getProxy` | `{PANDA_SERVER_URL}/server/panda/getProxy` |
| **Identity** | Production role | Pilot robot identity (`atlpilo2`), no production role (`/atlas/Role=NULL`) | Pilot robot identity (`atlpilo2`), no production role (`/atlas/Role=NULL`) |
| **When present** | Always | User job on a non-unified analysis queue with a pilot container (and payload proxy verification enabled) | User job on a unified dispatch queue |
| **File location** | Outside the job work directory, e.g. `/pool/condor/dir_2724986/x509up_u25606_prod` | Job work directory: `<basename>-payload.proxy` | Job work directory: `<basename>-unified.proxy` |
| **Checked** | Before each job download (at least 72 h required); every 10 min during a job | Every 10 min while the payload is running | Every 10 min while the payload is running, and once more before stage-out |
| **Renewed mid-job** | Yes (job monitor, see [Pilot proxy](#pilot-proxy)) | Yes (see [Renewal of job proxies](#renewal-of-job-proxies)) | Yes (see [Renewal of job proxies](#renewal-of-job-proxies)) |

`<basename>` is the file name of the pilot proxy without any `.proxy` suffix. Job proxy names always end in `.proxy`, e.g. `x509up_u25606_prod-payload.proxy`.

## Where the downloads come from

All proxy downloads go to the PanDA server credentials API. The request is a `GET` with the parameters shown in the table above.

**`PANDA_SERVER_URL`** is set at pilot start from the `--url` and `--port` options, defaulting to the `[Pilot] pandaserver` value in `pilot/util/default.cfg`:

```
pandaserver: https://pandaserver.cern.ch:25443
```

The alias `pandaserver.cern.ch` is replaced by a randomly chosen node resolved through DNS, for basic load balancing. A payload proxy download on CERN-PTEST therefore looks like this in the pilot log:

```
url = https://aipanda090.cern.ch:25443/api/v1/creds/get_proxy, secure = True, compressed = True, ipv = IPv6, method = GET
params = {'role': 'atlas', 'dn': 'atlpilo2'}
loaded X.509 client cert/key from '/pool/condor/dir_2724986/x509up_u25606_prod'
```

**Authentication.** The request is always authenticated with the pilot proxy as X.509 client certificate. Proxy downloads never use OIDC tokens, even on queues where tokens are enabled for other server communication. A renewal of the pilot proxy therefore has to succeed while the current pilot proxy is still valid.

**The VOMS role** is chosen from the proxy type:

| Requested role | `role` parameter | Extra parameters |
|---|---|---|
| Production (pilot proxy renewal) | `atlas:/atlas/Role=production` | none |
| User (payload and unified dispatch proxies) | `atlas` | `dn=atlpilo2` |

**Failure handling.** If the new endpoint does not answer, the pilot falls back to the legacy endpoint `/server/panda/getProxy`. Transient network errors are retried, 10 s apart, for up to 3 attempts in total. Server-side failures are not retried.

**Server-side cache.** The server appears to serve proxies from a cache: a payload proxy downloaded at 12:58 already had `timeleft 94:56:23`, i.e. it had been issued about an hour earlier.

## Pilot proxy

**Used for:**

- PanDA server communication, including all proxy downloads. The proxy file is re-read on every request, so a renewed proxy is picked up immediately.
- Stage-in on all queues. This includes user jobs on unified dispatch queues: only their stage-out switches to the user proxy.
- Stage-out on all queues, except the output stage-out of user jobs on unified dispatch queues.
- Log stage-out everywhere.
- Rucio traces.
- The payload of production jobs, and of user jobs that do not get a payload proxy (no pilot container, or payload proxy verification disabled).

**Verification:**

- Before each job download, the pilot proxy must have at least 72 h left. Otherwise the pilot does not ask for a new job (error `PROXYTOOSHORT`).
- While a job is being monitored, the proxy is checked every `proxy_verification_time` seconds (default 600). arcproxy runs once and later checks are served from a cache.

**Renewal (existing mechanism):**

- When less than 40 minutes remain (1 h minus 20 min grace), the job monitor downloads a new production proxy and writes it over the proxy in use.
- If the download fails, the payload is killed (`NOVOMSPROXY`).
- Renewal only happens while a job is being monitored. Between jobs, the 72 h requirement applies instead.

The limitations of this mechanism are listed under [Known limitations and open items](#known-limitations-and-open-items).

## Payload proxy

The payload proxy gives user payloads on non-unified analysis queues a proxy without the production role.

**Downloaded:** once per job at job validation, and only when all of the following hold:

- The job is a user (analysis) job.
- The queue type is not `unified`.
- The queue uses a pilot container.
- Proxy verification and payload proxy verification are both enabled.
- `payload_proxy_from_server` is `True` in `default.cfg`.

If the download or verification fails, the job fails at validation with `PAYLOADPROXYDOWNLOADFAILURE` (1391).

**Used for:** everything inside the payload container, including direct I/O. It is not used for stage-out; stage-out on these queues uses the pilot proxy.

**Renewed, visible and removed:** it is renewed as described in [Renewal of job proxies](#renewal-of-job-proxies), made visible to the running payload as described in [Visibility inside the payload container](#visibility-inside-the-payload-container), and removed before the log tarball is created.

## Unified dispatch user proxy

On unified dispatch queues the pilot starts with a production proxy. For user jobs, this proxy is too powerful, so a proxy without the production role is downloaded into the job work directory and recorded in `X509_UNIFIED_DISPATCH`.

**Used for:**

- The payload container.
- The remote file-open check container.
- Output stage-out. For the duration of the stage-out, the pilot switches `X509_USER_PROXY` to this proxy and switches it back afterwards.

**Renewed and removed:**

- It is renewed while the payload is running, and once more right before stage-out. The stage-out itself may take long, and the job monitor no longer checks the proxy once the job has left the running state.
- It is removed at the end of the output stage-out, and again (as a safety net) before the log tarball is created.

## Renewal of job proxies

The payload proxy and the unified dispatch user proxy are called *job proxies* here. They are renewed by the ATLAS user plugin itself. The generic renewal of the pilot proxy in the job monitor would download a production proxy, which must never replace a job proxy.

**Periodic check:**

1. Every `proxy_verification_time` seconds (default 600) while the job is in state `running`, the job monitor asks the user plugin to verify the job proxies.
2. The validity is read from the arcproxy cache. arcproxy runs exactly once per downloaded proxy, at download time. Both the certificate and the VOMS attribute end times are considered, and the earlier one counts.
3. If less than 40 minutes remain (the same threshold as for the pilot proxy), the proxy is renewed.

**Renewal steps:**

1. A new proxy with the user role is downloaded to `<proxy>.tmp` next to the proxy in use.
2. The new proxy is verified with arcproxy, which also refreshes the cache entry.
3. Only after a successful verification is it moved over the proxy in use. The move is a single atomic replacement in the same directory, so a reader never sees a partial file.

**If the renewal fails** (download, verification or replacement):

- The proxy in use and its cached validity are left untouched, and the attempt is repeated at the next check.
- The job is only failed once the proxy has less than 10 minutes left. The pilot then records `PAYLOADPROXYDOWNLOADFAILURE` (1391) and kills the payload.

**Safeguards:**

- Only one renewal runs at a time. The job monitor and stage-out threads share a lock, and a proxy renewed by the other thread while waiting is not renewed again.
- If the job has moved on while a proxy was being renewed (e.g. stage-out already removed it), the renewed file is removed again.
- A stale cache entry from a previous job is cleared before a new job proxy is verified.

```mermaid
flowchart TD
    A[Job monitor, every proxy_verification_time s] --> B{job.state == running?}
    B -- no --> Z[skip]
    B -- yes --> C{cached validity known?}
    C -- no --> Y[warn once, cannot verify or renew]
    C -- yes --> D{less than 40 min left?}
    D -- no --> Z
    D -- yes --> E[download new user proxy to proxy.tmp]
    E --> F{download and verification OK?}
    F -- yes --> G[atomically replace proxy in use]
    F -- no --> H{less than 10 min left?}
    H -- no --> I[keep current proxy, retry at next check]
    H -- yes --> J[error 1391, kill payload]
```

## Visibility inside the payload container

**Why a renewed proxy is invisible by default.** When ALRB starts the payload container, it copies the proxy given by `X509_USER_PROXY` into the container home and points `X509_USER_PROXY` to that copy.

**How the pilot fixes this for job proxies:**

1. The job proxies live in the job work directory, which is mounted as `/srv` inside the container.
2. The pilot writes `pilot_proxy_presetup.sh` into the work directory. The script contains only the path of the proxy as seen inside the container, never the proxy itself:

   ```bash
   #!/bin/bash
   # Created by the PanDA pilot. Sourced inside the payload container via ALRB_CONT_PRESETUP, so that
   # the payload uses the job proxy in /srv (renewed by the pilot during the job) instead of ALRB's copy.
   export X509_USER_PROXY=/srv/x509up_u25606_prod-payload.proxy
   ```

3. The payload setup command sets `ALRB_CONT_PRESETUP` before setupATLAS:

   ```
   export X509_USER_PROXY=<work dir>/x509up_u25606_prod-payload.proxy;export ALRB_CONT_PRESETUP="source /srv/pilot_proxy_presetup.sh";...
   ```

4. Inside the container, ALRB evaluates `ALRB_CONT_PRESETUP` as a command before its own setup. The payload therefore sees `X509_USER_PROXY=/srv/x509up_u25606_prod-payload.proxy`, and each renewal replaces that file in place.

**Why the script must be sourced, not executed.** An `export` in a script that runs as a separate process is lost when the process exits. Setting `ALRB_CONT_PRESETUP` to the proxy file itself makes ALRB try to execute the proxy:

```
/alrb/.bashrc: line 93: /srv/x509up_u25606_prod-payload.proxy: Permission denied
```

**Site-level settings.** If a site already sets `ALRB_CONT_PRESETUP`, the pilot does not override it. A warning is logged, and in that case the payload does not see renewed proxies.

## Derived copies

These are not separate proxies, but they matter for which file a process actually reads.

| Copy | Where | Updated on renewal? |
|---|---|---|
| ALRB's copy | Payload container home | No. Bypassed for job proxies via `ALRB_CONT_PRESETUP`; not bypassed for payloads running with the pilot proxy. |
| Stage-in/out containers | Started fresh for every transfer | Always read the current file. |
| `<proxy>.tmp` | Next to the job proxy during a renewal | Temporary; removed on success, on failure and before the log tarball. |
| Read-only file system fallback | `PILOT_HOME` | Written by the download code if the target directory is not writable; the download then redirects `X509_USER_PROXY` there. The job proxy renewal refuses such a download and undoes the redirect. |

## Cleanup and security

**Before the log tarball is created,** the pilot removes every job proxy from the work directory. This covers:

- the paths known from `X509_UNIFIED_DISPATCH` and the pilot cache;
- the names the pilot generates for job proxies;
- any `.tmp` leftovers from a renewal.

`X509_UNIFIED_DISPATCH` and the cached payload proxy path are then reset, so they cannot leak into the next job. Only files located directly in the work directory are removed.

As a second safety net, all job proxy names end in `.proxy`, which matches the ATLAS redundant-file cleanup pattern `*proxy`.

`pilot_proxy_presetup.sh` contains only a path and may appear in the log tarball.

## Configuration

| Setting | Where | Default | Effect |
|---|---|---|---|
| `-t`, `--noproxyverification` | Pilot option | verification on | Disables all proxy verification: no payload proxy and no renewal of any proxy. |
| `-u`, `--verifypayloadproxy` | Pilot option | verification on | Despite its name, the flag *disables* payload proxy verification (and therefore the payload proxy). |
| `proxy_verification_time` | `pilot/util/default.cfg`, `[Pilot]` | `600` | Interval in seconds for the periodic checks of the pilot proxy and the job proxies. |
| `payload_proxy_from_server` | `pilot/util/default.cfg`, `[Pilot]` | `True` | Whether a payload proxy is downloaded at all. |
| `pandaserver` | `pilot/util/default.cfg`, `[Pilot]` | `https://pandaserver.cern.ch:25443` | PanDA server used for all downloads (overridden by `--url` / `--port`). |
| `ALRB_CONT_PRESETUP` | Site environment | unset | If set by the site, the pilot does not set its own value. |

`pilot/user/atlas/default.cfg` is an identical copy that the configuration loader does not read. If `HARVESTER_PILOT_CONFIG` is set, that file is read instead of `pilot/util/default.cfg`.

## Error codes

| Code | Name | Meaning in the proxy context |
|---|---|---|
| 1163 | `NOPROXY` | No valid grid proxy (pilot proxy). |
| 1177 | `NOVOMSPROXY` | Pilot proxy renewal failed during a job; the payload is killed. |
| 1370 | `VOMSPROXYABOUTTOEXPIRE` | Internal code, not a failure: tells the job monitor to renew the pilot proxy. |
| 1373 | `CERTIFICATEHASEXPIRED` | The proxy certificate has expired; the payload is killed. |
| 1382 | `PROXYTOOSHORT` | Pilot proxy has less than 72 h left before a job download; no new job is taken. |
| 1391 | `PAYLOADPROXYDOWNLOADFAILURE` | A job proxy could not be downloaded or verified at job start, or could not be renewed before it expired (payload killed). |

## Testing the renewal

The renewal can be tested with a short job by making the pilot believe that the job proxies expire soon.

**Test settings:**

| File | Line | Test value | Release value |
|---|---|---|---|
| `pilot/user/atlas/proxy.py` | 59 | `_TEST_JOB_PROXY_LIFETIME = 2700` | `_TEST_JOB_PROXY_LIFETIME = 0` |
| `pilot/util/default.cfg` | 154 | `proxy_verification_time: 60` | `proxy_verification_time: 600` |

`_TEST_JOB_PROXY_LIFETIME` clamps the cached validity of the job proxies (never the pilot proxy) to at most that many seconds from each verification. It must be larger than the 40 minute threshold, otherwise the verification of the downloaded proxy itself fails. With the values above, a renewal happens about every 6 minutes, i.e. three renewals in a 20 minute job.

The unit tests in `pilot/test/test_job_proxy_renewal.py` (`TestReleaseGuards`) fail if either test value is left in place, so neither can be released by accident.

**Expected pilot log**, counting from the job proxy download (T):

1. **At T:** `TEST MODE: clamping the validity of the payload proxy to 2700 s` and `caching the validity ends from arcproxy: cache['payload'] = [...]`.
2. **About every 60 s:** `cache: check proxy validity ...`, without an arcproxy call.
3. **Around T+6, T+12 and T+18 minutes:**
   - `the payload proxy is about to expire - downloading a new one for ...`
   - the download to `...-payload.proxy.tmp`
   - the `voms-proxy-info` dump
   - exactly one arcproxy call
   - `renewed the payload proxy: ... (valid until ...)`

**Checking what the payload sees.** Have the test payload print the proxy's inode once a minute:

```bash
for i in $(seq 1 20); do
  echo "$(date +%T) $X509_USER_PROXY inode=$(stat -c %i $X509_USER_PROXY) mtime=$(stat -c %y $X509_USER_PROXY | cut -c12-19) md5=$(md5sum < $X509_USER_PROXY | cut -c1-8)"
  sleep 60
done
```

The inode and mtime should change at each renewal, while `X509_USER_PROXY` stays `/srv/...`. Because of the server-side cache, the md5 may stay the same; the inode change still proves that the payload sees the renewed file.

The unified dispatch path, including the renewal before stage-out, needs a separate test on a unified dispatch queue.

## Known limitations and open items

**Pilot proxy (existing renewal mechanism):**

- Payload containers that use the pilot proxy (production jobs, and user jobs without a payload proxy) never see a renewed pilot proxy, since ALRB's copy is used and the proxy lives outside the work directory.
- The renewed proxy is written over the proxy in use before it has been verified.
- The renewal window is 30 minutes (40 minutes threshold, job killed on the first failed download).
- The cached check can mask an expiring certificate when the certificate ends before the VOMS attribute. For server-issued proxies both end times have been measured to be identical; for the pilot proxy provided by Harvester this has not been checked.
- A renewal of the pilot proxy that happens while the unified dispatch stage-out has switched `X509_USER_PROXY` would write a production proxy into the user proxy's path.

**Very long jobs (up to 8 days):**

- The pilot's maximum running time is taken from the job's `maxwalltime` (push mode), otherwise `PQ.maxtime`, otherwise `--lifetime` (default 324000 s = 90 h). Queues intended for such jobs need `PQ.maxtime` (or the job walltime) and the batch walltime set accordingly, or the job is failed with `REACHEDMAXTIME` (1213).
- Every such job depends on at least two renewals of every proxy it uses. An earlier renewal threshold, acceptance of a renewed proxy only if it is newer than the current one (because of the server-side cache), and the same early renewal for the pilot proxy are under discussion.

**Other:**

- On sites without arcproxy, job proxies cannot be verified and are therefore not renewed (the same applies to the pilot proxy).
- Token-based storage access (e.g. a Rucio client requesting tokens) is not covered yet. If the token request is authenticated with the X.509 proxy, the mechanism above still applies. Direct I/O with token-only storage would need a token inside the payload container, renewed in the same way.