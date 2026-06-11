# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-saturating-add-sub.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-saturating-add-sub.s`
Purpose: covers scalar saturating add/sub and unary accumulate forms: `sqadd/uqadd/sqsub/uqsub/suqadd/usqadd`. Important symbols are full `b/h/s/d` unary coverage for the accumulate mnemonics and binary coverage across the same classes. Integration role is scalar overflow-handling coverage complementary to vector saturating add/sub; risk is no diagnostics. Study note: `suqadd` and `usqadd` are easy to forget; this file shows they are unary scalar operations.
