# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_combined.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_combined.s`
Purpose: mixed-workload Hexagon regression covering many relocation classes in one object. Key symbols are `main`, `leaf`, `helper`, `plt_call`, `ext_call`, `hi_insn`, `lo_insn`, and `data_val`; integration ensures extenders, duplexes, branches, PLT-style calls, and hi/lo address materialization all coexist correctly. Risk: broad but intentionally realistic, so failures may indicate interaction bugs rather than single-edge issues.
