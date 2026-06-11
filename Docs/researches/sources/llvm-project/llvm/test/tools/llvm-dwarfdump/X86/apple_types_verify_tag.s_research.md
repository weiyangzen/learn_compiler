# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/apple_types_verify_tag.s

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/apple_types_verify_tag.s`
Negative verifier test for `.apple_types` tag consistency. The debug info contains a base type `int`, but the accelerator table records the DIE tag as `DW_TAG_ptr_to_member_type` (`31`), and the check expects a mismatch diagnostic against the actual `DW_TAG_base_type`. This exercises cross-checking between accelerator metadata and DIE contents. Risk is semantic brittleness if verifier wording or accepted tag aliases change.
