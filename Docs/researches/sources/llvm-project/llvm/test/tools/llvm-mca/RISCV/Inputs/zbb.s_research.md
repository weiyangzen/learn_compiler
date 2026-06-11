# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/zbb.s

Source group: `group-007075-d52d72dc088d`
Grouped report: `Docs/researches/groups/group-007075-d52d72dc088d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/zbb.s`
- Purpose: input corpus for scalar `Zbb` bit-manipulation instructions.
- Important symbols/configuration: spans boolean ops (`andn/orn/xnor`), bit counting (`clz/ctz/cpop` and `w` forms), min/max, sign/zero extension, rotates including immediates, `orc.b`, and `rev8`.
- Dependencies: requires `Zbb` enablement in the parent test.
- Integration role: reusable source set for parser/scheduler coverage of a broad `Zbb` subset.
- Risks: not exhaustive for all `Zbb` encodings, and absence of `CHECK:` lines means regressions depend on the upstream consumer.
- Study notes: pairing base and `w`-suffixed forms makes this useful for distinguishing RV64 word-operation handling.
