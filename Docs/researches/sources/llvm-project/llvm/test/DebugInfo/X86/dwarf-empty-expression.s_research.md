# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarf-empty-expression.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarf-empty-expression.s`
Purpose: verifies DWARFv5 loclists can encode an empty location expression. The `.debug_loclists` table contains one `DW_LLE_offset_pair` whose expression size byte is `0`, followed by end-of-list; expected dump prints `<empty>`. Dependency is loclists parsing with zero-length exprloc acceptance. Study note: empty expressions are edge cases that frequently trigger parser assumptions.
