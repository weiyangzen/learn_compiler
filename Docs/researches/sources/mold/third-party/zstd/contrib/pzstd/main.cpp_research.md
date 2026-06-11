# Research: sources/mold/third-party/zstd/contrib/pzstd/main.cpp

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/main.cpp`
- Purpose: thin CLI entrypoint delegating to `Options::parse()` and `pzstdMain()`.
- Important symbols/deps: `Options::Status` switch maps parse failures/messages to shell exit codes.
- Risks/study notes: almost all behavior lives in `Options` and `Pzstd`; this file is only wiring.
