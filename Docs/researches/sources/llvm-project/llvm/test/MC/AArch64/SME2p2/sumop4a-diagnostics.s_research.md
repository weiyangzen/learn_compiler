# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/sumop4a-diagnostics.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/sumop4a-diagnostics.s`
- Purpose: negative tests for `sumop4a`.
- Key coverage: invalid tile range, low-bank/high-bank source placement, vector-list structure, and wrong source element suffixes for `.s` vs `.d` destinations.
- Dependencies: `+sme-mop4,+sme-i16i64`.
- Risks/study notes: concise reference for unsigned MOP4A operand restrictions; largely mirrors the signed diagnostic file.
