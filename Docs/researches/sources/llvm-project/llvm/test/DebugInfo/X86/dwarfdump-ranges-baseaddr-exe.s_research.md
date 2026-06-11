# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-ranges-baseaddr-exe.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-ranges-baseaddr-exe.s`
Purpose: checks range-list base-address handling on a linked executable input, not just a relocatable object. The test itself is only a harness around a prebuilt ELF binary and asserts resolved `DW_AT_low_pc` plus three concrete ranges. Dependency is `llvm-dwarfdump -v` against a real executable image. Risk: executable relocation/application behavior differs from object-file-relative cases.
