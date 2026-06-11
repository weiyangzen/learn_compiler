# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_debug_info.s

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_debug_info.s`
Purpose: high-coverage negative test for `.debug_info` unit-header chain checking plus later semantic verification. It deliberately mixes an invalid `DW_AT_stmt_list` form (`DW_FORM_block4` comment mismatch to verifier expectation), missing line table for `DW_AT_decl_file`, incompatible `DW_AT_type`, a malformed second unit root, and a trailing oversized/invalid unit; integration spans header-chain parsing and non-dwo unit verification, and the risk is that one malformed unit must not prevent diagnostics from later units/errors.
