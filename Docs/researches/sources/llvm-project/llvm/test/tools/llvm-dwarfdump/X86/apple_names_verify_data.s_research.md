# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/apple_names_verify_data.s

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/apple_names_verify_data.s`
Negative verification test for `.apple_names` data integrity. It intentionally encodes an invalid bucket hash index, invalid HashData offset, and invalid DIE offset/form combination, with `FileCheck` matching the verifier’s error messages. Dependencies are on `llvm-dwarfdump -verify` and Apple accelerator validation logic, not normal dumping. Risk is output-message brittleness because the checks pin exact diagnostic wording and order.
