# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/usmlall.s

Source group: `group-006725-58fb550941fc`
Grouped report: `Docs/researches/groups/group-006725-58fb550941fc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/usmlall.s`
Very large positive test for `usmlall`, effectively a matrix over plain Z sources, indexed lanes, `vgx2`/`vgx4` grouped lists, and paired-list forms targeting `za.s[...]`. Important configuration is standard SME2 MC round-tripping; canonical printer behavior is exercised heavily through equivalent spellings like `{z0.b-z1.b}` and explicit lists. Its integration role is broad: this is both opcode-bit coverage and parser/printer normalization coverage for a complex widening multiply-accumulate family. Risk is high maintenance load and hidden gaps: exhaustive-looking data may still omit malformed-but-nearby cases, so the paired diagnostics file is essential.
