# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_compatible_tags.s

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_compatible_tags.s`
Purpose: negative verifier test for `DW_AT_abstract_origin` pointing at incompatible tag kinds. The hand-patched Darwin assembly builds real code and debug info for `f1/f2/main`, then deliberately makes one subprogram origin point to a `DW_TAG_base_type` and one inlined-subroutine origin point to a `DW_TAG_compile_unit`; integration is type/tag compatibility checking for reference attributes, and the fragile area is keeping the modified ref4 offsets landing exactly on the intended DIEs.
