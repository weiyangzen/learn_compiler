# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-reduce-pairwise.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-reduce-pairwise.s`
Purpose: tests scalar pairwise reductions from vector inputs: integer `addp d0, v1.2d` and FP `faddp` from `v?.2h/2s/2d`. Important symbols include the accepted uppercase arrangement spelling `v3.2H` via a duplicate source line; config is `+neon,+fullfp16`. Integration role is parser flexibility plus scalar-reduction coverage distinct from vector pairwise ops; risk is small instruction set and no negative syntax checks. Study note: this is one of the few places where vector input reduces directly to a scalar destination in these tests.
