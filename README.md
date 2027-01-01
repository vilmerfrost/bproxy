# bproxy v1.2.0

A local flight recorder and circuit breaker for agent traffic: LLM APIs over HTTP, and MCP servers over stdio.
Written in Blood `0.0.30`, without Python. TLS comes from a linked AWS-LC. macOS (arm64) and Linux (x86_64).

Use this instead of unmonitored HTTP/MCP calls. Run `bproxy --help` or add `--help` to any command for an example,
the off switch and exit codes. `bproxy --version` prints `bproxy 1.2.0`.

```sh
bproxy http --upstream https://api.anthropic.com --log llm.jsonl --quota-out quota.json
ANTHROPIC_BASE_URL=http://127.0.0.1:8787 your-agent

bproxy mcp --log mcp.jsonl -- npx some-mcp-server

bproxy stats llm.jsonl
bproxy inspect llm.jsonl --errors-only --json
```

- **It stays out of the way.** Answers go out before bproxy reads them. Streams arrive event by event, byte for byte.
- **It stops loops.** The seventh identical failure, or the seventh identical tool round, is answered here and costs nothing.
- **It remembers.** One JSON line per call: time to first token, duration, tokens, rate limits, errors. The log is also the
  cassette for `--replay`, which needs no network, no key and no server.
- **It keeps secrets off the disk.** Keys reach the provider and nothing else. See [What is redacted](#what-is-redacted).
- **It tells `broute` how much is left.** `--quota-out` writes a schema 1 usage snapshot from the rate-limit headers.

## Build

You need Blood `0.0.30` and Clang 16 or newer.

```sh
blood pkg fetch && blood build --release -o ./bproxy
```

`blood pkg fetch` also downloads the static AWS-LC archive for your platform and checks its SHA-256.

## `bproxy http`

| Option | Meaning |
|---|---|
| `--upstream URL` | Where requests go, `http` or `https`. A path in it is put before every request path |
| `--listen ADDR` | Loopback only. Default `127.0.0.1:8787`; port 0 picks one, and standard error says which |
| `--ready-file FILE` | Atomically writes the bound URL and PID at startup, mode 0600 |
| `--log FILE` | Appends one line per exchange, mode 0600 |
| `--log-requests` | Keeps request bodies too, redacted. Off by default |
| `--quota-out FILE` | Atomically updates the snapshot from live exchanges, mode 0600. Queued updates share a write |
| `--account ID`, `--provider NAME` | Names in the snapshot. The provider is guessed from the host, then from the path |
| `--max-loops N`, `--loop-window SECS` | Repeats before the breaker trips (6, 0 turns it off) within this time (300) |
| `--loop-status CODE` | 508 or 429 for a tripped request. Default 508 |
| `--replay FILE` | Answers from a cassette. Nothing is sent anywhere. Cannot be combined with `--upstream` |
| `--strict-replay` | With `--replay`: each recorded answer once, and exit 1 if the run and the cassette differ. See [Strict replay](#strict-replay) |
| `--max-body`, `--max-capture`, `--timeout`, `--max-conns` | 64 MiB per request, 16 MiB kept per answer, 600 s of silence, 128 connections |

Use `--listen 127.0.0.1:0 --ready-file ready.json` for automated launches. A successful bind writes
`{"listen":"http://127.0.0.1:54321","pid":1234}` with the actual address and PID. Use a fresh filename or check the PID.
The receipt stays after shutdown. The proxy checks the quota directory before announcing readiness and leaves an old snapshot
intact until live data arrives. Use distinct files for the receipt, quota, log and replay.

bproxy adds nothing to a request but `Accept-Encoding: identity`, because a compressed answer hides its token counts. It
replaces `Host`, drops the headers that belong to one connection, and passes everything else on as it came.

Errors of its own look like the provider's: `{"type":"error","error":{"type":"<code>",...},"bproxy":{...}}` with an
`x-bproxy` header. The codes are `loop_detected`, `replay_miss` (404),
with `--strict-replay` also `replay_exhausted` and `replay_missing_body` (404), `upstream_unreachable` and `upstream_broke_off` (502),
`bad_answer` (502 for an invalid upstream response head), `too_many_connections` (503), `upstream_timeout` (504), `body_too_large` (413), `head_too_large` (431), `bad_request` (400) and `upgrade_unsupported` (501).
Every locally generated error response is logged to `--log` (redacted, without keeping oversized or unparsed request bodies) and counted in `bproxy stats`, without polluting `--quota-out` or `--replay` cassettes.

## `bproxy mcp`

```sh
bproxy mcp [--log FILE] [--max-loops N] [--loop-window SECS] [--max-capture BYTES] -- COMMAND [ARGS...]
bproxy mcp --replay FILE [--strict-replay] [--log FILE] [--max-loops N] [--loop-window SECS] [--max-capture BYTES]
```

Put it in front of the server command in the client's configuration. Messages may stand on lines of their own or behind
`Content-Length` heads. bproxy passes them on with every byte, and exits with the status of the server. When the session ends,
the server and everything it started in its process group ends too.

A log line holds the request with its answer. Notifications, and requests of the server, get lines of their own.
Messages over `--max-capture` pass through without inspection in either framing, even when a read contains several messages.
Local replies use the framing of the current request. A slow server pauses input. Partial writes resume at the first unsent
byte in the same buffer. Without a log, pending calls retain the identifiers and breaker data and skip the JSON copy.

## The breaker

An agent that is stuck repeats itself in two ways, and bproxy looks for both:

1. **The same request after a failure.** The whole request is the fingerprint. A plain success clears it, so polling is no loop.
2. **The same tool, the same input, the same result, again.** The history grows, so no two requests are equal. The fingerprint is
   the last tool call with its result, within one conversation. This works for the Anthropic, OpenAI and Gemini formats.

A refusal returns `508` (or `429`) with `x-should-retry: false`. Read `bproxy.reason` in the JSON response.
For `request_failure`, check the upstream response. For `tool_loop`, change the input or approach.
A failed HTTP request that contains a tool result counts toward request failures only. In MCP
only failing calls count. A tripped `tools/call` gets a tool result with `isError: true`, because that is what the model reads;
other requests get error `-32050`.

The breaker keeps up to 4,096 fingerprints. When it needs space it drops the least recently updated one.

## Reports

```sh
bproxy stats calls.jsonl --json
bproxy inspect calls.jsonl --tool read_file --loops-only --json
bproxy inspect calls.jsonl --record 12 --json
```

`stats`, `inspect`, and replay cassette loading share the same record validator. `stats` and summary `inspect` skip bodies and headers. Lines that are not valid JSON or lack core record fields (such as a valid RFC 9110 HTTP method token and explicit integer status `100`–`599`, a valid empty-method `4xx`/`5xx` local refusal with an error code, an explicit integer status `0` transport error with a non-empty `error`, or a valid MCP `from` and method/tool/error) increment `bad_lines` without inflating `calls` or `errors` and are rejected by cassette loading. `stats` reports `cache_write_tokens` and shows nonzero writes
in text. Some providers include cached tokens in input. The provider total remains authoritative. JSON includes
`status_4xx`, `status_5xx` and `error_counts` by HTTP status or error code, with local breaker refusals under `loop_detected`, and `models` with calls and
total tokens per named model. Text output prints `4xx`/`5xx` totals and sorted `errors by code:` when errors occurred. Calls include replays and all local refusals (`400`, `413`, `431`, `501`, `502`, `503`, `504`, `508`). Token totals exclude replays and loop trips. The first eight error
codes and four model names get individual entries. Further names go into `other`.

`inspect` numbers valid records from 1 before filtering. Combine `--errors-only`, `--loops-only` and an exact
`--tool NAME` match. The last `--limit N` matches appear in log order (default 20). `--record N` selects one original
record and exits 1 if missing or filtered out. It returns metadata, response headers, rate limits, omission reasons
and redacted previews of up to 4096 UTF-8 bytes each for body and request. Check `body_truncated`, `request_truncated`
and `headers_omitted` for cuts. Binary bodies have no preview. Use `--json` for compact output.

## Replay

A request finds its answer by SHA-256 over method, target and body; for MCP over method and parameters, without `_meta`.
Headers do not count, so a replay needs no key. A request that was recorded several times gets its answers in that order, then
the last one again. A miss is an error (`404`, or `-32051`), never a call to the real server.

A replay sends what the log holds. If something was redacted, the replay has `[REDACTED]` in its place, and the record says
`"redacted":true`. A recorded stream comes back at once, not at its old pace. An answer that was cut off, was larger than
`--max-capture`, or held a secret spread over several events or MCP JSON text pieces has no body to replay; `body_omitted` says why.

A cassette may contain both HTTP and MCP records: `bproxy http --replay` loads only `http` records and `bproxy mcp --replay`
loads only `mcp` records, skipping valid records of the other kind as well as local breaker refusals (`loop_tripped`).
Under `--strict-replay`, every line in the file must still decode as a valid HTTP or MCP record, unused-answer tracking
applies only to the selected kind, and a cassette with no replayable records of that kind fails at startup.

### Strict replay

The usual replay forgives: it repeats the last answer when a client asks once more. Add `--strict-replay` to `http` or `mcp`
when a test has to prove that a run makes exactly the recorded requests. It then works like this:

- Each recorded answer is given once, in the order of the recording for that request. Different requests may come in any order.
- One request too many gets `replay_exhausted`. The last answer is never repeated.
- An answer without a body to replay, because it was cut off, too large or withheld, gets `replay_missing_body` with the reason.
  A recorded attempt that got no answer counts as such an occurrence too.
- At the end bproxy checks that every answer was asked for. HTTP ends with SIGTERM or SIGINT, MCP with the end of its input.
  Anything unused, missed, exhausted or without a body gives exit 1 and one line on standard error that counts each kind and names up
  to three unused requests.
- A cassette with a line that cannot be read is refused at the start, because a lost line is a lost answer.

HTTP errors have status `404` and `x-should-retry: false`. MCP errors have code `-32051` and the name in `data.code`. The breaker
works during a replay as well. Pass `--max-loops 0` if the run repeats itself on purpose.

## What is redacted

Everything passes through [`bsafe`](https://github.com/vilmerfrost/bsafe) and a second pass of its own before it is written.

- **Request headers are never logged.** `Authorization`, `x-api-key`, `api-key` and `Cookie` cannot reach a log.
- **Response headers** such as `Set-Cookie`, `Proxy-Authorization` and `X-API-Key` lose their values regardless of case.
  The rule also covers quota headers. Only recognized token counters and reset times get an exception for the word `token`.
- **Bodies, paths and errors** lose values under secret names (`password`, `api_key`, ...) and tokens of a known shape: `sk-`,
  `ghp_`, `gho_`, `github_pat_`, `glpat-`, `xox?-`, `AKIA`, `AIza`, `Bearer ...` and more. JSON stays JSON.
- JSON field names are decoded before matching. A secret field loses its entire value, including any nested object or array.
- **A token spread over several stream events or MCP JSON text pieces** causes the recorder to omit the body. Detection follows field changes such as
  `thinking` to `text`, and new blocks that open with an empty text.

**This has limits.** A password in a sentence, or a key of a shape nobody knows, looks like any other word and is logged. Logs hold
prompts and answers. Treat them as private.

## The quota snapshot

Read from `anthropic-ratelimit-*` (also the `unified` ones of subscriptions), `x-ratelimit-*`, `x-codex-*` and `retry-after`:

```json
{"schema":1,"quota_source":"bproxy","provider":"claude","headroom_pct":19.0,"resets_at":"2099-01-01T00:00:00Z",
 "recent_429":0,"burn_tokens_per_min":1000.0,"accounts":[{"id":"claude","windows":[{"kind":"session","used_percent":81.0}]}]}
```

The tightest limit gives `headroom_pct`. A 429 leaves 0 until its `retry-after` is over. `recent_429` and the burn rate cover
the last 30 minutes. Use it with `broute pick --usage-snapshot quota.json`.

Without `--quota-out`, the recorder keeps no quota history. With only `--quota-out`, it skips log construction,
body redaction and cassette hashing. Replays and local breaker responses do not consume quota or discard pending updates.

## Speed

Torture checks 3 and 20 measure this on your machine. These numbers come from one Apple silicon Mac and one Linux x86_64
machine, over loopback, with log and quota on.

| | macOS arm64 | Linux x86_64 |
|---|---:|---:|
| Added per HTTP round trip, p50 | 7 to 19 µs | 24 to 39 µs |
| bproxy's own time per HTTP request, p50 / p95 | 3 to 6 / 6 to 13 µs | 7 to 9 / 16 to 18 µs |
| bproxy's own time per MCP call, p50 / p95 | 1 / 2 to 4 µs | 5 to 6 / 6 to 11 µs |

The table dates from 1.0.1. On macOS, version 1.1.0 took 3 / 8 µs of its own per HTTP request and 2 / 4 µs per MCP call. On shared Linux virtual machines it added
21 to 43 µs at the median, and 99 µs in one run on a busy one. The 95th percentile there follows the load of the machine.

The breaker reads top-level request fields in one pass and reuses the whole-request fingerprint. With `--max-loops 0`,
it skips message indexing and fingerprinting. The recorder handles cleaning, cassette hashing and disk writes; when a slow
log or paused FIFO stalls writes, scrubbed JSONL lines spill to an unlinked private `0600` temp file and drain in order
without blocking connections or dropping records. If disk or log writes genuinely fail and records are lost, bproxy exits non-zero.
Without a log, SSE usage is read event by event and the recorder queue holds no request or response bodies.

Each client connection has one poller for as long as it lives. While a slow client holds up an answer, the poller waits for
that client only, and a stream that stays blocked changes no registration between waits. The queue between the accept loop and the connection
tasks holds `--max-conns` clients, so a burst up to that limit gets no `503`.

The proxy caches upstream addresses for 60 seconds, tries the last working address first, and refreshes after a failed
cached list. Intermediate addresses get 250 ms each. TLS uploads use body slices of at most 64 KiB. Idle connections
can process TLS control records between requests. On SIGTERM or SIGINT the proxy allows up to two seconds for answers
to finish before cancelling socket waits.

## Limits

- **TLS to the upstream is young.** The engine is [AWS-LC](https://github.com/aws/aws-lc), linked into the program, so no system
  OpenSSL is needed. Blood's `tls`, `tls.io` and `tls.awslc` packages around it are an early pre-alpha that nobody has audited.
  bproxy speaks TLS 1.3 only. It checks certificates against the roots of the system, and torture check 13 proves that a false
  one gets no key. If that is not enough for you, run a TLS client you trust, such as `stunnel`, and give bproxy its `http://` address.
- **A request is read whole before it goes out**, because the breaker has to see it first. Answers stream.
- HTTP/1.1 only: no HTTP/2, WebSockets or `CONNECT`.
- Only loopback addresses are served, without a password. Every local process can use the proxy, with its own key.
- One `bproxy http` has one upstream and one account.
- The log only grows. Nothing rotates it.
- The breaker's memory ends with the process. MCP batches pass, but the breaker does not look into them.

## Off switch and exit status

`BPROXY_OFF=1` turns bproxy off after validating flags: `mcp` hands its own streams to the server and stays out, `http` and `mcp --replay` exit with 78, and contradictory targets still exit with 2.

Exit status: 0 done, 1 failed, 2 wrong usage, 78 turned off. `mcp` exits with the status of its server.

Unknown flags, missing or empty option values, missing log arguments for `stats` and `inspect`, contradictory target combinations (`http --upstream` with `--replay`, or `mcp --replay` with `-- COMMAND`), and missing proxy targets
exit with 2. Standard error names the problem and shows a valid command. Use `--log=-name` or `./-name` for a file
whose name starts with a dash. Everything after `mcp`'s `--` belongs to the server, including `--help`.

## Torture checks

`bproxy torture-check --all` runs the built program against real sockets and processes: a scripted upstream, an impostor with a
false certificate, and an MCP server that misbehaves on request. A check that cannot run counts as failed. `--only N` runs one.

1. Bytes in both directions: chunks, `HEAD`, early hints, pipelining, 64 MiB
2. Live event streams, time to first token, tokens of two dialects
3. Added latency under 1 ms
4. 24 secrets in headers, queries, bodies and streams, also split over events and blocks: none on the disk
5. Rate limits, atomic 0600 snapshot, 429
6. Damaged, cut and silent streams, conflicting response lengths, invalid status lines and a
   `Connection` header that names `Content-Length`
7. Tool loops, provider failures and filtered inspection
8. HTTP replay, byte for byte, offline
9. Size and connection limits, request smuggling
10. A client that hangs up lets the upstream go
11. Shutdown with a running stream, an idle client and one that never reads
12. 24 clients at once
13. A false certificate gets no key
14. Help, version, 30 invalid command lines, a dead upstream and `BPROXY_OFF=1`
15. `stats`, `inspect`, `doctor`, and a log that a crash cut off
16. MCP bytes in both framings, junk and exit status included
17. MCP requests from both sides
18. The MCP breaker
19. MCP replay, byte for byte, twice
20. MCP overhead under 100 µs at the median
21. MCP secrets
22. No process outlives its session, grandchildren included
23. MCP with `BPROXY_OFF=1`
24. A file and `/dev/null` as standard input
25. A private launch receipt, port conflicts, quota validation, large uploads and quota-only streaming
26. A 4 MiB MCP call, a second call and EOF with a slow reader
27. A 256 KiB TLS upload and connection reuse after a KeyUpdate
28. Strict replay over HTTP and MCP: exact runs, a retry too many, unused answers and a missing body
29. Three bursts of 64 clients on 64 places, without a 503
30. Local rejections (`413`, chunked `413`, `508`, `504`, concurrent mixed `200`/`413`) logged, redacted and counted in `stats`
31. Replay circuit breaker enforcement (`--replay` and `--strict-replay`, `--max-loops 1` and `6`, HTTP and MCP) and incomplete JSONL `bad_lines` validation in `stats`
32. WHATWG SSE `data:` stream parsing (LF, CRLF, bare CR, chunk-split CRLF, leading UTF-8 BOM, comments, EOF uncommitted-event discard vs terminated `\n\n` dispatch, prose control, and exact 1 MiB / 1 MiB+1 boundary parity) across live, `--replay` and `--strict-replay`, multiline SSE/JSON secret redaction (`redacted: true`, zero leaks across disk, `stats`, `inspect`, and replay), plus unified HTTP JSONL record validation across `stats`, `inspect`, and replay
33. Strict-FIFO paused-FIFO ordering (16 MiB first body + 4,095 follow-ups with `--log-requests`, 0 out-of-order records), sustained paused-FIFO overload beyond `OVERFLOW_CAP` (68,016/68,016 lossless delivery via private unlinked `0600` spill file), 64 workers × 24 (1,536 total requests) mixed binary/UTF-8 requests under a 1.2 s paused FIFO with zero spurious 503s, paused-FIFO multiline SSE secret redaction (`redacted: true`, zero leaks), `mcp --replay` closed-FIFO `EPIPE` exit-1 handling (no `SIGPIPE` crash), and exit-2 rejection of conflicting `http --upstream --replay` and `mcp --replay -- [COMMAND]` targets both normally and under `BPROXY_OFF=1`

## Local telemetry

`btelemetry` 0.4.0 appends a local JSON line with the tool, a known command
name, project directory name, elapsed time, peak RSS, stdout bytes written
by the CLI, estimated tokens and exit status.
The outcome is `refused` when the loop breaker trips, the proxy blocks an unsafe address or the recorder withholds a stream or MCP response containing a split secret. It records no arguments or
output content and sends nothing over the network.
Output written directly by a child to inherited descriptors is outside the count.

The log defaults to `$XDG_CACHE_HOME/bloodtools/telemetry.jsonl` or
`~/.cache/bloodtools/telemetry.jsonl`. Set `BLOODTOOLS_TELEMETRY_FILE` to
choose a file. Set `BLOODTOOLS_TELEMETRY=0` or `BLOODTOOLS_NO_TELEMETRY=1`
to disable recording, including in sensitive project directories.
`BLOODTOOLS_TELEMETRY_MODEL`, `BLOODTOOLS_TELEMETRY_ACCOUNT` and `BLOODTOOLS_TELEMETRY_PROVIDER` add short names to each line.

## Dependencies

| Package | Source | For |
|---|---|---|
| `bsafe` 0.4.0 | Git, commit `5909e486fe6172e4fce9e4db148a1c7afb95220c`, `caps: [.Fs]` | Redaction |
| `tls`, `tls.io`, `tls.awslc` | Blood `0.0.30`. `tls.awslc` links a pinned static AWS-LC archive | `https` upstreams |
| `btelemetry` 0.4.0 | Git, commit `550f76d80d85b262344aac10eccbf5ebeb0be5d8` | Local CLI metrics |

MIT license, see [LICENSE](LICENSE).
