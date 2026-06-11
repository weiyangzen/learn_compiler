# Research: sources/llvm-project/llvm/tools/llvm-size/CMakeLists.txt

Source group: `group-007217-1b822b57676c`
Grouped report: `Docs/researches/groups/group-007217-1b822b57676c_research.md`

## `sources/llvm-project/llvm/tools/llvm-size/CMakeLists.txt`
- Defines `llvm-size`, generates `Opts.inc` from `Opts.td`, and enables driver generation plus optional GNU symlink installation.
- Integration note: option parsing is tablegen-driven rather than `cl::opt`-based.
