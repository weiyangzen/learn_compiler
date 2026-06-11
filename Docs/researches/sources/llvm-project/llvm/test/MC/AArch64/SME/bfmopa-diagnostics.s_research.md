# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/bfmopa-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/bfmopa-diagnostics.s`
Negative test for BF16 matrix outer-product accumulate `bfmopa`, covering invalid ZA tiles, restricted predicates, wrong predicate qualifiers, and wrong source element widths. The expected legal shape is `za[0-3].s, p?/m, p?/m, z?.h, z?.h`. Integration role is parser and semantic validation for BF16 widening matrix ops.
