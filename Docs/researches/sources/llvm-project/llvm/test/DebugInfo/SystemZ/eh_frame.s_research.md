# Research: sources/llvm-project/llvm/test/DebugInfo/SystemZ/eh_frame.s

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/SystemZ/eh_frame.s`
- Purpose: SystemZ `.eh_frame` encoding test using a realistic prologue/epilogue with GPR/FPR saves.
- Important symbols/config: `check_largest_class` emits multiple `.cfi_offset` and `.cfi_def_cfa_offset`; `llvm-objdump -s` bytes are checked against a fixed CIE/FDE layout.
- Dependencies/integration: backend-specific CFI lowering for `s390x-linux-gnu`.
- Risks/study notes: comments include the expected readelf rendering, which is the semantic source of truth behind the raw byte checks.
