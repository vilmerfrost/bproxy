# CLAUDE.md: `bproxy` v1.2.0

1. **Rule #1:** run `blood guide`, `blood guide std`, `blood guide packages`, `blood guide list` and `blood show <symbol>` before you write
   Blood code. Never guess Rust or Zig syntax.
2. Follow [AGENTS.md](AGENTS.md): 0% Python, `provide { std.sys.Host }` and the `tls.Tls` layer in `main.blood` and tests only, functions of 450 lines or less.
3. **No secret on the disk.** Only the recorder writes traffic after `src/scrub.blood` cleans it. The ready file holds the bound URL and PID. Request headers are never recorded.
4. Gate: `blood check && blood lint && blood test` (`56` tests), a release build, `./bproxy torture-check --all` (`33/33`), then
   `bsynth scan --repo . --json`. No findings.
5. `bsafe` and `btelemetry` are `.Git` dependencies at fixed commits. After a change of `rev` run `blood pkg lock` and update README.md.
6. [README.md](README.md) changes with the behavior, in the same commit.
