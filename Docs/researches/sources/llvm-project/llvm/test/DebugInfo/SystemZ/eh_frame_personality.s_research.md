# Research: sources/llvm-project/llvm/test/DebugInfo/SystemZ/eh_frame_personality.s

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/SystemZ/eh_frame_personality.s`
- Purpose: SystemZ unwind test covering personality and LSDA augmentation encoding.
- Important symbols/config: `foo` uses `.cfi_personality 155, DW.ref.__gxx_personality_v0` and `.cfi_lsda 27, .Lexception0`; a COMDAT data object defines `DW.ref.__gxx_personality_v0`.
- Dependencies/integration: tests CIE augmentation string `"zPLR"` and FDE augmentation payload emission.
- Risks/study notes: byte-level checks are sensitive to relocation/augmentation encoding choices; this is ABI-facing unwind metadata.
