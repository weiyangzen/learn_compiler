# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/callsite-invalid.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/callsite-invalid.s`
- Purpose/role: negative DWARF verifier test for a `DW_TAG_call_site` attached to `main` when the subprogram lacks the required call-related attribute; it checks `llvm-dwarfdump -verify` emits the expected error chain.
- Key points: hand-written Mach-O x86_64 text plus DWARF5 `.debug_abbrev/.debug_info/.debug_names`; the commented-out `DW_AT_call_all_calls` lines are the deliberate defect, with `DW_AT_call_origin` still present. Study this as a minimal reproducer for parent/child DIE semantic validation, not just structural decoding.
