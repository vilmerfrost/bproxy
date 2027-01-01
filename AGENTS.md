# AGENTS.md: `bproxy` v1.2.0

## Rule #1: run `blood guide` first

Before you write or edit Blood code, run `blood guide`, `blood guide std`, `blood guide packages`, `blood guide ffi` and
`blood guide list`, and `blood show <symbol>` for every signature you use. Never guess Rust, Zig or Go syntax.

## Use it

- `bproxy http --upstream URL --log FILE`, then point the client's base URL at the address on standard error. Add `--listen 0 --ready-file ready.json` for the bound URL and PID.
- `bproxy mcp --log FILE -- COMMAND` in front of an MCP server. Standard output belongs to the protocol.
- `bproxy stats LOG --json` first, then `bproxy inspect LOG --errors-only --json`. Use `--tool NAME`, `--loops-only` and `--record N` for bounded detail. Raw log lines hold whole answers.
- `--replay LOG --strict-replay` in tests: each recorded answer once, exit 1 on a retry too many, an unused answer or a missing body.
- On HTTP `508` or a local `429`, read `bproxy.reason`. Check the upstream for `request_failure` and change the tool input for `tool_loop`.

## Layout

| File | Holds |
|---|---|
| `src/main.blood` | The only `provide { std.sys.Host }` outside tests |
| `src/cli.blood`, `src/args.blood` | Commands, options, help, exit status |
| `src/server.blood` | Accept loop, connection limit, shutdown |
| `src/http.blood` | One client connection: hear, ask, relay, replay, refuse |
| `src/link.blood`, `src/trust.blood` | The upstream connection, plain or TLS |
| `src/wire.blood` | HTTP/1.1 heads, body framing, URLs. Pure |
| `src/usage.blood` | First token, tokens, model and error of an answer. Pure |
| `src/breaker.blood` | Fingerprints and their counts. Pure |
| `src/mcp.blood`, `src/rpc.blood` | The stdio wiretap; message framing and JSON-RPC (pure) |
| `src/places.blood` | Byte positions in a JSON text. `Cursor.offset()` counts from its own slice, not from the document |
| `src/record.blood` | The log line, and the recorder task that owns all writes |
| `src/scrub.blood` | Redaction |
| `src/quota.blood` | Rate-limit headers to a schema 1 snapshot |
| `src/cassette.blood`, `src/report.blood`, `src/doctor.blood` | Replay, `stats` and `inspect`, `doctor` |
| `src/bproxy_tests.blood`, `src/regress_tests.blood` | Fast tests of single parts; tests for faults that were fixed, with sockets and whole cassettes |
| `src/lab*.blood`, `src/mock.blood`, `src/torture*.blood` | The torture suite. `bproxy mock-mcp` is its MCP server and stays out of the help |

## Rules for changes

- **0% Python.** Blood only: no other language, wrapper or test script.
- Functions stay at 450 lines or less, with the smallest `needs` that works. No `provide` in library code.
- **Nothing is written before `scrub.blood` has seen it.** Only the recorder writes traffic. The ready file contains only the bound URL and PID. Request headers never enter
  an `Exchange`. Errors on standard error name no header values, URLs with queries or bodies.
- Bytes go out before they are parsed. A parser that fails skips; it never changes or holds back an answer.
- Nothing slow on the way of an answer: hashing, cleaning and disk belong to the recorder.
- `wire.blood` refuses what two parties could read in two ways. Do not make it more generous.
- An answer to a refused client goes through `linger`. Closing a socket with unread bytes destroys the answer.
- No random bytes, no TLS. Never put a fixed seed in `link.blood`.
- A replay never reaches the network. A miss is an error.
- `tolerate(try ...)` marks a failure that changes nothing. Everything else is reported.
- Only `cassette.blood` decides what a replay may answer. Without `--strict-replay` the last answer still repeats. Mixed HTTP/MCP cassettes validate every line via `decode_log_record` and filter takes to the requested `kind` (skipping valid records of the other kind and `loop_tripped` entries; `--strict-replay` tracks unused answers for the selected `kind` only and rejects any malformed line).
- `desk.open` counts every accepted client once. Whoever refuses or drops a counted client gives its place back first (`Desk.hand_over`).
- `Watch` owns all registrations of its poller. Nothing else registers there, and a wait for a slow client leaves the upstream out.
- `tls.Tls` is provided in `main.blood` (`tls.awslc.Sys, tls.awslc.Live`) and in tests only. The `tls.io` constructors close the socket when they fail: never close it again.
- `check_rotation` keeps its peer on `tls.TlsServer`, the pure Blood engine, because it drives `Session.update_keys` itself.
- An upstream must not remove `Content-Length` through its `Connection` header.
- The breaker counts failed requests separately from successful tool rounds. Reuse the request fingerprint at settlement.
- No personal paths, private names or real secrets. Planted secrets in tests hold the word `SECRET`.
- README.md changes with the behavior, in the same commit.

## Before you commit

```sh
blood check && blood lint && blood test                             # 56 tests
blood build --release -o ./bproxy && ./bproxy torture-check --all   # 33/33
bsynth scan --repo . --json                                         # 0 hazards
```

`--only N` runs one check. Checks do not share files or ports and can run side by side, except 2, 3, 17 and 20, which measure time.
Linux needs `clang` and `lld` for `blood test` and `blood build`.
