# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/umops.s

Source group: `group-006725-58fb550941fc`
Grouped report: `Docs/researches/groups/group-006725-58fb550941fc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umops.s`
Positive encoding/disassembly test for `umops`. Like `umopa.s`, it uses a compact representative sample over `za?.s`, `p?/m`, and `z?.h` operands, but with different opcode bit patterns and expected encodings. It depends only on SME2 support in the MC layer and validates exact bytes plus unknown-disassembly behavior when `-sme2` is forced. Risk is limited breadth: this is a spot-check file, not an exhaustive operand-cross-product.
