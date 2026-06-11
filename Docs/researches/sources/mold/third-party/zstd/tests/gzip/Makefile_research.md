# Research: sources/mold/third-party/zstd/tests/gzip/Makefile

Source group: `group-007452-846bebb9ac48`
Grouped report: `Docs/researches/groups/group-007452-846bebb9ac48_research.md`

## `sources/mold/third-party/zstd/tests/gzip/Makefile`
Purpose: small test harness Makefile for gzip-compatibility shell tests against the zstd program fronted as `gzip`.

Important symbols/configuration:
- `PRGDIR = ../../programs` builds the main `zstd` binary.
- `export PATH := .:$(PATH)` ensures the local `gzip` symlink shadows system gzip.
- `all` enumerates selected shell tests; `test-gzip-env` is commented out and `help-version.sh` is not included here.
- Pattern rule `test-%: zstd` invokes `./test-driver.sh` with Automake-style `.log`/`.trs` outputs.
- OS gate: tests only enabled for a specific `uname` allowlist.

Dependencies:
- `../../programs` make targets.
- Local `test-driver.sh`.
- Shell test scripts named `*.sh`.
- Host tools: `ln`, `make`, shell, `uname`.

Integration role:
- Bridges the zstd CLI into a gzip-compatible test environment by symlinking `gzip -> ../../programs/zstd`.
- Produces TAP/Automake-adjacent artifacts (`.trs`, `.log`) expected by test infrastructure.

Risks:
- Test coverage is platform-limited by the `uname` filter; unsupported systems silently lack the `test-%` rule.
- PATH shadowing can hide accidental dependence on system `gzip`, but also makes debugging environment issues trickier.
- The selected `all` list is curated; unlisted scripts in the directory are not run by default.

Study notes:
- The core behavior is the `zstd` target plus local symlink creation.
- `clean` delegates to `$(PRGDIR)` and removes test result artifacts only.
