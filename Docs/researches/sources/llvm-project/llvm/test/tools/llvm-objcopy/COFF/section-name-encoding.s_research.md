# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/COFF/section-name-encoding.s

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/COFF/section-name-encoding.s`
Purpose: tests COFF section-name encoding used by `llvm-objcopy --add-section` for raw names, decimal string-table offsets, and base64 “double slash” offsets. Important symbols/configuration: adds sections `s1234567`, `s1234567z`, `sevendigitx`, `doubleslashv`; massive macro-generated padding sections grow the string table past thresholds. Dependencies/integration: validates writer logic for section-name serialization once names exceed 8 bytes and string-table offsets exceed 6 decimal digits. Risks/study notes: intentionally huge and tricky; the comments document the encoding math and ordering assumptions.
