# Research: sources/llvm-project/llvm/tools/llvm-size/Opts.td

Source group: `group-007217-1b822b57676c`
Grouped report: `Docs/researches/groups/group-007217-1b822b57676c_research.md`

## `sources/llvm-project/llvm/tools/llvm-size/Opts.td`
- Declarative option schema for `llvm-size`, including GNU-compatible aliases and Mach-O-specific options (`--arch`, `-l`, `--exclude-pagezero`).
- Study note: aliases (`-A`, `-B`, `-d`, `-m`, `-o`, `-t`, `-x`) are part of compatibility behavior and drive the generated opt parser.
