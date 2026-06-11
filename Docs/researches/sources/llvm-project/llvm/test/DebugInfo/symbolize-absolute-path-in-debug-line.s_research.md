# Research: sources/llvm-project/llvm/test/DebugInfo/symbolize-absolute-path-in-debug-line.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/symbolize-absolute-path-in-debug-line.s`
Purpose: verify absolute file paths embedded directly in `.debug_line` are preserved and not recomposed incorrectly. The custom line-table header injects `FILEPATH` into the filename table at assembly time, and the CU/subprogram DWARF is just enough for symbolizer context. Risk: line-table bytes are handwritten, so header-length and opcode details are easy failure points.
