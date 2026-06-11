# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-ranges-baseaddr.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-ranges-baseaddr.s`
Purpose: tests legacy `.debug_ranges` with base-address selection entries and also two failure modes. The first CU has valid ranges spanning `.text` and `.text.foo1`, the second points `DW_AT_ranges` past the section, and the third points at an invalid list body. Dependencies are range-list decoding, section-relative symbol resolution, and diagnostic paths. Study note: comments/checks make clear how base-address entries switch section context.
