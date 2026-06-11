# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfclamp-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfclamp-diagnostics.s`
Negative test for `bfclamp`. It only checks element-width mismatches, confirming the instruction is strictly `.h`-typed.

Integration role: minimal parser validation for a simple BF16 clamp opcode. Study note: absence of predicate or movprfx hazards here reflects a simpler operand shape than `bfadd/bfmul`.
