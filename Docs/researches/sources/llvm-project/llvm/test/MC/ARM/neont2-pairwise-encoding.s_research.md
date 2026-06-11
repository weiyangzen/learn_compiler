# Research: sources/llvm-project/llvm/test/MC/ARM/neont2-pairwise-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neont2-pairwise-encoding.s`
Thumb-2 pairwise-operation test covering `vpadd`, pairwise long add `vpaddl`, pairwise accumulate long `vpadal`, pairwise min `vpmin`, and pairwise max `vpmax`. Important coverage includes mixed element sizes, signed/unsigned/f32 variants, and both `d` and `q` forms where applicable. This integrates reductions/permutations with arithmetic encoding and is a good study file for pairwise NEON instruction families.
