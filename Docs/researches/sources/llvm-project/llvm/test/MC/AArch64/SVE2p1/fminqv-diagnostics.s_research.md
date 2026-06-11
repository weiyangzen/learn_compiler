# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fminqv-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fminqv-diagnostics.s`
Negative diagnostic file for `fminqv`. It checks restricted predicates, destination class, and element-width compatibility.

Integration role: parser stability for floating minimum reductions. Study note: one of the repeated `qv` grammar tests; differences are semantic/opcode-level, not structural.
