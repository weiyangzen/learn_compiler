# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/smop4a-16to32.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/smop4a-16to32.s`
- Purpose: positive encoding test for signed integer widening `smop4a` from 16-bit inputs to 32-bit accumulation.
- Key coverage: single/list permutations with `za?.s`, low-bank first sources and high-bank second sources, exact bytes, and `sme-mop4` gating.
- Integration role: integer counterpart to FP widening MOP4 tests.
- Risks/study notes: compare with `smop4s-16to32.s` to isolate `a` vs `s` opcode-bit differences.
