# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-fp-compare.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-fp-compare.s`
Purpose: scalar FP compare-mask coverage, including register-register, compare-to-zero, and absolute compare forms (`fcmeq/fcmge/fcmgt/fcmle/fcmlt/facge/facgt`). Important config is `+neon,+fullfp16`; symbols include accepted zero spellings `#0.0`, `#0`, and `#0x0`, plus half/single/double scalar classes. Integration role is parser normalization and encoding coverage for scalar FP predicates; risk is no alias forms like reversed absolute compares. Study note: repeated CHECK lines confirm that integer-looking zero literals normalize to FP zero syntax.
