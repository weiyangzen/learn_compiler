# Research: sources/llvm-project/llvm/test/MC/X86/AES-64.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/X86/AES-64.s`
Purpose: 64-bit counterpart of the AES-NI encoding test with REX implications. Important coverage is the same instruction family as the 32-bit file but now spans `%xmm15` vs low registers and 64-bit addressing forms, so the bytes validate REX prefixes and 64-bit ModRM/SIB encodings. Risk: similarly broad and byte-sensitive. Study note: comparing this against `AES-32.s` isolates where REX and 64-bit addressing alter encodings.
