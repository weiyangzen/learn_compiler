# Research: sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-error.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-error.s`
Purpose: negative addressing-mode validation for AMX tile load/store instructions. It checks RIP-relative forms of `tileloadd`, `tileloaddt1`, and `tilestored` are rejected with `invalid operand for instruction`. Risk: exact diagnostic text is pinned. Study note: this documents a concrete addressing restriction in AMX memory forms.
