# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-ranges-unrelocated.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-ranges-unrelocated.s`
Purpose: verifies dwarfdump can still present useful `.debug_ranges` from unrelocated object data, including section names and unique-section indices in verbose mode. The CU’s `DW_AT_low_pc` is zero and the range tuples are raw symbol references from `.text.foo1` and distinct `.text.foo2` sections. Dependencies are relocatable object reading and verbose/raw/diff output modes. Risk: tests presentation logic when absolute addresses are not yet known.
