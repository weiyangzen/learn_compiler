# Research: sources/llvm-project/llvm/tools/llvm-dwp/Opts.td

Source group: `group-007201-b776dc06ead5`
Grouped report: `Docs/researches/groups/group-007201-b776dc06ead5_research.md`

## `sources/llvm-project/llvm/tools/llvm-dwp/Opts.td`
- Purpose: declarative command-line spec for `llvm-dwp`.
- Important configuration: defines `-e` executable inputs, `-o` output, overflow behavior (`--continue-on-cu-index-overflow[=continue|soft-stop]`), DWARF64 string-offset promotion modes, and `--prioritize-discard-path`.
- Dependencies/integration: tablegen emits `Opts.inc`, used by `llvm-dwp.cpp`.
- Risks/study notes: string-valued joined options must match parser branches exactly; help text encodes policy choices around truncation and DWARF64 promotion.
