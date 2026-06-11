# Research: sources/llvm-project/llvm/test/MC/X86/raoint-64-att.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/raoint-64-att.s`
Purpose: mixed x86_64/addr32 AT&T coverage for RAO-INT, testing both 64-bit `qword` forms on `%r9` and 32-bit-address forms that require `0x67` in long mode. Important symbols: `%rip` forms, `%esp/%esi` addressing under `0x67`, and prefix-selected `aadd/aand/aor/axor`. Integration role: checks address-size override interaction with a new instruction family; risk is omission of `0x67` or bad long-mode encodings.
