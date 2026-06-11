# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_noext_branch.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/Hexagon/ELF_hexagon_noext_branch.s`
Purpose: verifies non-extended Hexagon branch relocations when assembler relaxation is suppressed with explicit `#target` syntax. `main` covers B15, B13, B9, and B7-style branches to `helper`; integration checks only the largest contiguous field runs, matching the relocation masks’ fragmented layout.
