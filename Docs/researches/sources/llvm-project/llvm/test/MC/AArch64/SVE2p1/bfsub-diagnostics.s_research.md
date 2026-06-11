# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfsub-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfsub-diagnostics.s`
Negative test for `bfsub`, covering restricted merge predicates, width mismatches, and movprfx hazard after predicated `movprfx`.

Integration role: parser stability for BF16 subtraction. Study note: same contract shape as `bfadd`, making these files a good pair for opcode-only deltas.
