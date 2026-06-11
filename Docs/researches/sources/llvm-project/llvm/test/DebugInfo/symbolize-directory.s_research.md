# Research: sources/llvm-project/llvm/test/DebugInfo/symbolize-directory.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/symbolize-directory.s`
Purpose: verify DWARF v5 `.file` directory entries are surfaced correctly by symbolizer. The key configuration is `.file 0 "/home" "0.cc"` and `.file 1 "/tmp" "1.cc"` plus a minimal CU with `DW_AT_stmt_list`; integration checks that addresses in two NOPs resolve to fully qualified paths. Risk: section comments contain a typo (`DW_FROM_sec_offset`) but encoded bytes are what matter.
