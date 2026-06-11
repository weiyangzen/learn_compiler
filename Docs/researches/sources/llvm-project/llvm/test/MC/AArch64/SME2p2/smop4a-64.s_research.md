# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p2/smop4a-64.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p2/smop4a-64.s`
- Purpose: positive test for signed integer widening `smop4a` to 64-bit accumulation.
- Key symbols/config: requires `+sme-mop4,+sme-i16i64`; uses `za?.d` and half-precision source operands/lists; verifies exact encodings and unknown disassembly without MOP4.
- Integration role: confirms 64-bit integer accumulation variant is separately feature-gated.
- Risks/study notes: this file is also a concrete reference for `za0`-`za7` availability on `.d` destinations.
