# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/sancov/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/sancov/BUILD.gn`
Builds `sancov` via `driver_executable`, with generated option defs and broad disassembler/symbolizer deps across all targets. Role is sanitizer coverage inspection with target-aware decoding. Risk/study: all-target disassembler linkage is expensive and can expose target registration issues.
