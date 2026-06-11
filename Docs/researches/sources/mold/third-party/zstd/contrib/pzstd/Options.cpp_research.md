# Research: sources/mold/third-party/zstd/contrib/pzstd/Options.cpp

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/Options.cpp`
- Purpose: CLI parser and policy engine for pzstd behavior.
- Important symbols/deps: `Options::parse()`, `defaultNumThreads()`, `usage()`, `getArgument()`, compression-level parsing, stdin/stdout handling, recursive expansion through `UTIL_createExpandedFNT()`, symlink filtering via `UTIL_isLink()`. Depends on zstd version/level APIs, `util.h`, and `ScopeGuard`.
- Risks/study notes: many options intentionally fail as unsupported (`--dictID`, sparse mode, benchmark flags, dictionary options). `-f` also implies follow-links and console-output forcing; verbosity auto-downgrades in pipe/multi-file modes, which affects interactive overwrite prompts and output behavior.
