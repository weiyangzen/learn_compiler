# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1q-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1q-diagnostics.s`
Negative test for `ld1q` gather-like addressing from `z?.d` plus optional `x` offset. It enforces restricted `p0..p7`, rejects wrong operand ordering (`[x0, z0.d]`), rejects `sp` as the GPR offset, and requires `.d` on the vector base register.

Integration role: parser validation for a more unusual vector-base addressing mode. Study note: this syntax is distinct from the scalar-base `ld1*_q` forms above.
