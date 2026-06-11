# Research: sources/llvm-project/llvm/test/DebugInfo/X86/unsupported-opcode_operands_table-debug-macro-v5.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/unsupported-opcode_operands_table-debug-macro-v5.s`
Purpose: negative test for `.debug_macro` v5 parsing when the `opcode_operands_table` flag is set. The only important configuration is the section header flag byte `4`; integration is through `llvm-dwarfdump -debug-macro` error reporting. Risk: very narrow coverage, but useful for guarding unsupported-header diagnostics.
