# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_split_cu.s

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_split_cu.s`
Purpose: negative verification coverage for malformed `.debug_info.dwo` split units. It includes multiple bad split compile/type units: null root DIE, mismatched unit/root tags, unsupported `DW_AT_location` encodings (`DW_FORM_data1`, `DW_FORM_loclistx` without needed context), and file-index checks with/without line tables; integration is the dwo-unit verifier and its aggregated error counts, and the risk is maintaining robust split-unit handling independent of normal units.
