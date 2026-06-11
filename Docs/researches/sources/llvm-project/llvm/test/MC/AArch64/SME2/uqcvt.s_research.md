# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/uqcvt.s

Source group: `group-006725-58fb550941fc`
Grouped report: `Docs/researches/groups/group-006725-58fb550941fc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/uqcvt.s`
Positive test for `uqcvt`, covering narrowing-style conversions from `{z?.s,z?.s}` to `z?.h`, `{z?.s-z?.s}` to `z?.b`, and `{z?.d-z?.d}` to `z?.h`. The file’s purpose is to pin the encoding distinction between 2-register and 4-register list forms and to ensure the disassembler prints canonical spaced list syntax. It uses the standard MC/FileCheck round-trip pattern with `+sme2`. Risk/study note: because the file is small, the operand alignment rules are better documented by the paired diagnostics file than by the positive cases alone.
