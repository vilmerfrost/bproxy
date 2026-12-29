# bproxy v1.0.1

A local flight recorder and circuit breaker for agent traffic: LLM APIs over HTTP, and MCP servers over stdio.
Pure Blood `0.0.26`; no Python. macOS (arm64) and Linux (x86_64).

Use this instead of unmonitored HTTP/MCP calls. Run `bproxy --help` or add `--help` to any command for an example,
the off switch and exit codes. `bproxy --version` prints `bproxy 1.0.1`.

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

You need Blood `0.0.26` and Clang 16 or newer.

```sh
blood pkg fetch && blood build --release -o ./bproxy
```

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
| `--replay FILE` | Answers from a cassette. Nothing is sent anywhere |
| `--max-body`, `--max-capture`, `--timeout`, `--max-conns` | 64 MiB per request, 16 MiB kept per answer, 600 s of silence, 128 connections |

Use `--listen 127.0.0.1:0 --ready-file ready.json` for automated launches. A successful bind writes
`{"listen":"http://127.0.0.1:54321","pid":1234}` with the actual address and PID. Use a fresh filename or check the PID.
The receipt stays after shutdown. The proxy checks the quota directory before announcing readiness and leaves an old snapshot
intact until live data arrives. Use distinct files for the receipt, quota, log and replay.

bproxy adds nothing to a request but `Accept-Encoding: identity`, because a compressed answer hides its token counts. It
replaces `Host`, drops the headers that belong to one connection, and passes everything else on as it came.

Errors of its own look like the provider's: `{"type":"error","error":{"type":"<code>",...},"bproxy":{...}}` with an
`x-bproxy` header. The codes are `loop_detected`, `replay_miss` (404), `upstream_unreachable` and `upstream_broke_off` (502),
`bad_answer` (502 for an invalid upstream response head), `upstream_timeout` (504), `body_too_large` (413), `head_too_large` (431), `bad_request` (400) and `upgrade_unsupported` (501).

## `bproxy mcp`

```sh
bproxy mcp [--log FILE] [--max-loops N] [--loop-window SECS] [--replay FILE] [--max-capture BYTES] -- COMMAND [ARGS...]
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

`stats` and summary `inspect` skip bodies and headers. `stats` reports `cache_write_tokens` and shows nonzero writes
in text. Some providers include cached tokens in input. The provider total remains authoritative. JSON includes
`error_counts` by HTTP status or error code, with local refusals under `loop_detected`, and `models` with calls and
total tokens per named model. Calls include replays and local refusals. Token totals exclude both. The first eight error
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
`--max-capture`, or held a secret spread over several events has no body to replay; `body_omitted` says why.

## What is redacted

Everything passes through [`bsafe`](https://github.com/vilmerfrost/bsafe) and a second pass of its own before it is written.

- **Request headers are never logged.** `Authorization`, `x-api-key`, `api-key` and `Cookie` cannot reach a log.
- **Response headers** such as `Set-Cookie`, `Proxy-Authorization` and `X-API-Key` lose their values regardless of case.
  The rule also covers quota headers. Only recognized token counters and reset times get an exception for the word `token`.
- **Bodies, paths and errors** lose values under secret names (`password`, `api_key`, ...) and tokens of a known shape: `sk-`,
  `ghp_`, `gho_`, `github_pat_`, `glpat-`, `xox?-`, `AKIA`, `AIza`, `Bearer ...` and more. JSON stays JSON.
- JSON field names are decoded before matching. A secret field loses its entire value, including any nested object or array.
- **A token spread over several stream events** causes the recorder to omit the body. Detection follows field changes such as `thinking` to `text`.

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

The breaker reads top-level request fields in one pass and reuses the whole-request fingerprint. With `--max-loops 0`,
it skips message indexing and fingerprinting. The recorder handles cleaning, cassette hashing and disk writes.
Without a log, SSE usage is read event by event and the recorder queue holds no request or response bodies.

The proxy caches upstream addresses for 60 seconds, tries the last working address first, and refreshes after a failed
cached list. Intermediate addresses get 250 ms each. TLS uploads use body slices of at most 64 KiB. Idle connections
can process TLS control records between requests. On SIGTERM or SIGINT the proxy allows up to two seconds for answers
to finish before cancelling socket waits.

## Limits

- **TLS to the upstream is young.** It is Blood's own `tls` package, an early pre-alpha that nobody has audited. It checks
  certificates against the roots of the system, and torture check 13 proves that a false one gets no key. If that is not
  enough for you, run a TLS client you trust, such as `stunnel`, and give bproxy its `http://` address.
- **A request is read whole before it goes out**, because the breaker has to see it first. Answers stream.
- HTTP/1.1 only: no HTTP/2, WebSockets or `CONNECT`.
- Only loopback addresses are served, without a password. Every local process can use the proxy, with its own key.
- One `bproxy http` has one upstream and one account.
- The log only grows. Nothing rotates it.
- The breaker's memory ends with the process. MCP batches pass, but the breaker does not look into them.

## Off switch and exit status

`BPROXY_OFF=1` turns bproxy off: `mcp` hands its own streams to the server and stays out, `http` exits with 78.

Exit status: 0 done, 1 failed, 2 wrong usage, 78 turned off. `mcp` exits with the status of its server.

Unknown flags, missing or empty option values, missing log arguments for `stats` and `inspect`, and missing proxy targets
exit with 2. Standard error names the problem and shows a valid command. Use `--log=-name` or `./-name` for a file
whose name starts with a dash. Everything after `mcp`'s `--` belongs to the server, including `--help`.

## Torture checks

`bproxy torture-check --all` runs the built program against real sockets and processes: a scripted upstream, an impostor with a
false certificate, and an MCP server that misbehaves on request. A check that cannot run counts as failed. `--only N` runs one.

1. Bytes in both directions: chunks, `HEAD`, early hints, pipelining, 64 MiB
2. Live event streams, time to first token, tokens of two dialects
3. Added latency under 1 ms
4. 23 secrets in headers, queries, bodies and streams: none on the disk
5. Rate limits, atomic 0600 snapshot, 429
6. Damaged, cut and silent streams, conflicting response lengths and invalid status lines
7. Tool loops, provider failures and filtered inspection
8. HTTP replay, byte for byte, offline
9. Size and connection limits, request smuggling
10. A client that hangs up lets the upstream go
11. Shutdown with a running stream, an idle client and one that never reads
12. 24 clients at once
13. A false certificate gets no key
14. Help, version, 28 invalid command lines, a dead upstream and `BPROXY_OFF=1`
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

## Local telemetry

`btelemetry` 0.1.0 appends a local JSON line with the tool, a known command
name, project directory name, elapsed time, peak RSS, stdout bytes written
by the CLI, estimated tokens and exit status. It records no arguments or
output content and sends nothing over the network.
Output written directly by a child to inherited descriptors is outside the count.

The log defaults to `$XDG_CACHE_HOME/bloodtools/telemetry.jsonl` or
`~/.cache/bloodtools/telemetry.jsonl`. Set `BLOODTOOLS_TELEMETRY_FILE` to
choose a file. Set `BLOODTOOLS_TELEMETRY=0` or `BLOODTOOLS_NO_TELEMETRY=1`
to disable recording, including in sensitive project directories.

## Dependencies

| Package | Source | For |
|---|---|---|
| `bsafe` | Git, commit `bd21c96f58007b7b8d8dda26775241bd849f531b`, `caps: [.Fs]` | Redaction |
| `tls`, `tls.io` | Blood `0.0.26` | `https` upstreams |
| `btelemetry` | Git, commit `eadbecc12be38da4d1345de07addf2e2ac8194b0` | Local CLI metrics |

MIT license, see [LICENSE](LICENSE).
