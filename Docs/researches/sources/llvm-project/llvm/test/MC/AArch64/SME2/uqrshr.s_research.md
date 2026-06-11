# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/uqrshr.s

Source group: `group-006725-58fb550941fc`
Grouped report: `Docs/researches/groups/group-006725-58fb550941fc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/uqrshr.s`
Positive encoding/disassembly test for `uqrshr`, covering `z.h <- {z.s-z.s}` with immediates, `z.b <- {z.s-z.s}` 4-register forms, and `z.h <- {z.d-z.d}` 4-register forms. Important configuration includes `llvm-objdump --no-print-imm-hex`, which stabilizes printed immediates for `FileCheck`. The file integrates immediate encoding, list parsing, and canonical disassembly formatting. Risk/study note: the immediate values are chosen as boundary-ish representatives but not a full range sweep.
