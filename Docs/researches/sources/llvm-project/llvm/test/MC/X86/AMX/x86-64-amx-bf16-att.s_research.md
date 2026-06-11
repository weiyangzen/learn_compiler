# Research: sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-bf16-att.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/X86/AMX/x86-64-amx-bf16-att.s`
Purpose: AT&T-syntax encoding coverage for `tdpbf16ps` on x86-64. Important content is repeated encodings for two operand triplets; the file’s role is narrow opcode verification. Risk: somewhat redundant within the AMX suite, but redundancy helps catch accidental syntax/encoder regressions. Study note: comments note SIB usage generally for AMX memory tests, though this file itself is register-only.
