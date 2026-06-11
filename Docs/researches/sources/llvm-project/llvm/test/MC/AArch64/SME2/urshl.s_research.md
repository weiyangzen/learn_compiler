# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/urshl.s

Source group: `group-006725-58fb550941fc`
Grouped report: `Docs/researches/groups/group-006725-58fb550941fc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/urshl.s`
Large positive test for `urshl`, spanning element widths `.h/.s/.d/.b`, two operand modes (single shift register vs shift vector list), and both 2-register and 4-register list groupings. The file’s purpose is to pin canonical disassembly for both brace-list syntaxes and exact opcode-field placement across the width/grouping matrix. It depends on the standard SME2 MC toolchain and serves as broad integration coverage for vector-list parsing plus encoder/decoder symmetry. Risk is mechanical maintenance cost: many nearly identical cases can drift if printer formatting or grouping aliases change.
