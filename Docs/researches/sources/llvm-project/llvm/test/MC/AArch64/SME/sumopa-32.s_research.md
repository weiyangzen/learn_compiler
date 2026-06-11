# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/sumopa-32.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/sumopa-32.s`
Positive test for SME `sumopa` accumulating 8-bit sources into `za?.s`. It fixes encodings, disassembly, SME gating, and unknown decoding without SME; legal operands are `za0-za3.s`, two `/m` predicates, and `z?.b` sources. Integration role is one quadrant of the outer-product instruction family; study note: the `.s` destination implies byte sources and base `+sme`, unlike the `.d` variant.
