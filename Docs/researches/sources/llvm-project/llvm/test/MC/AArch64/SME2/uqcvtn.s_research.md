# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/uqcvtn.s

Source group: `group-006725-58fb550941fc`
Grouped report: `Docs/researches/groups/group-006725-58fb550941fc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/uqcvtn.s`
Positive MC test for `uqcvtn`, with two legal forms: `z?.b` from `{z?.s-z?.s}` and `z?.h` from `{z?.d-z?.d}`. The important symbols are the vector-list ranges and destination element widths; no predicates or immediates are involved. Standard SME2 assembly/disassembly/unknown-feature checks make this an encoder/printer anchor for the mnemonic. Risk is that only a few aligned register starts are sampled, so parser corner cases live mostly in the diagnostics companion.
