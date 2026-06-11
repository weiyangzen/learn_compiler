# Research: sources/mold/third-party/blake3/b3sum/tests/cli_tests.rs

Source group: `group-007383-0def464b9802`
Grouped report: `Docs/researches/groups/group-007383-0def464b9802_research.md`

## `sources/mold/third-party/blake3/b3sum/tests/cli_tests.rs`
- Purpose and role: end-to-end CLI coverage for the built `b3sum` binary via `env!("CARGO_BIN_EXE_b3sum")`, validating stdout/stderr formats, exit behavior, and option interactions instead of internal APIs.
- Important symbols and dependencies: uses `duct::cmd` for process execution, `tempfile` and `std::fs` for fixtures, and direct `blake3` computations for expected outputs; covers `--tag`, `--raw`, `--no-names`, `--length`, `--seek`, `--keyed`, `--derive-key`, `--no-mmap`, `--check`, `--quiet`, globbing, newline/backslash escaping, and invalid Unicode handling.
- Risks and study notes: several tests are platform-gated and encode platform policy directly; `test_globbing` explicitly relies on glob expansion order and notes it may be fragile; `test_invalid_unicode_on_unix` short-circuits on platforms that refuse such filenames, so Linux is the strongest target for studying path edge cases.
