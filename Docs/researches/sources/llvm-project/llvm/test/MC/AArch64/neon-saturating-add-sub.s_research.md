# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-saturating-add-sub.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-saturating-add-sub.s`
Purpose: covers vector saturating add/sub families `sqadd/uqadd/sqsub/uqsub` across byte through doubleword lanes. Important symbols are signed/unsigned separation and full inclusion of `.2d`; config is plain `+neon`. Integration role is core overflow-handling arithmetic coverage; risk is no unary accumulate forms here because those live in scalar/SIMD misc tests. Study note: this file plus the scalar saturating add/sub file make a useful vector-vs-scalar comparison set.
