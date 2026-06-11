# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/DW_AT_object_pointer.s

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/DW_AT_object_pointer.s`
Large hand-written Mach-O DWARF fixture checking that `DW_AT_object_pointer` is dumped on C++ constructors and tied to the correct artificial `this` parameter. The debug info models class `A`, member `m_a`, free function `foo`, constructor declarations/specifications, and Apple accelerator tables (`__apple_names`, `__apple_types`, etc.); `FileCheck` asserts `DW_AT_type`, `DW_AT_specification`, and `DW_AT_object_pointer ()`. Dependencies include Mach-O DWARF parsing, reference resolution, and Apple accelerator reading. Risk is high because DIE offsets, string offsets, and accelerator-table payloads are all manually aligned.
