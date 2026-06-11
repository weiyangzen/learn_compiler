# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/apple-names-die-offset-ref.s

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/apple-names-die-offset-ref.s`
Companion Apple accelerator test where the atom form is `DW_FORM_ref4` instead of `DW_FORM_data4`. It again sets die-offset base `1`, but encodes the stored offset as `Ldie_main-Ldebug_info-1`, expecting dwarfdump to add the base back. Integration role is to verify the opposite branch from the previous file. The pair together documents the intended distinction cleanly.
