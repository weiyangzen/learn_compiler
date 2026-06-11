# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_no_linkage_name.s

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_no_linkage_name.s`
Purpose: ensures verifier/debug-names logic does not require accelerator-table coverage for a type’s `DW_AT_linkage_name`. The Swift-produced assembly contains many DIEs and a `.debug_names` index, but the checked behavior focuses on the `Bool` type with linkage name `"$SSbD"` being present in `.debug_info` yet absent from the accel table; integration is verifier interaction with `-debug-names`, and the risk is over-validating linkage names for non-subprogram entities.
