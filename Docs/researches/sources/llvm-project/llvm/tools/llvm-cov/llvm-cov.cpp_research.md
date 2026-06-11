# Research: sources/llvm-project/llvm/tools/llvm-cov/llvm-cov.cpp

Source group: `group-007200-7776ac961884`
Grouped report: `Docs/researches/groups/group-007200-7776ac961884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cov/llvm-cov.cpp`
Top-level dispatcher for llvm-cov subcommands. Important symbols are the forward declarations for `showMain`, `reportMain`, `exportMain`, `convertForTestingMain`, `gcovMain`, plus `helpMain` and `versionMain`; `main` selects behavior by executable stem or first CLI token via `StringSwitch`. Dependencies are minimal LLVM support utilities (`InitLLVM`, `CommandLine`, `Process`, `Path`); integration role is the front door for llvm-cov’s multi-tool CLI. Risk/study notes: it rewrites `argv[1]` to include the subcommand in the invocation string, so subcommands see a synthetic program name.
