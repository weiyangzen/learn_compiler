# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/sub.s

Source group: `group-006722-4468824589fa`
Grouped report: `Docs/researches/groups/group-006722-4468824589fa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/sub.s`
Purpose: exhaustive positive coverage for ZA `sub` forms across `.s` and `.d`, `vgx2`/`vgx4`, one-source accumulate/update aliases, vector third operands, and grouped third operands.
Important symbols/configuration: repeated paired cases show alias normalization where omitted `vgx2`/`vgx4` is printed canonically; `RUN:` requires both `+sme2` and `+sme-i16i64`.
Dependencies/integration: stresses SME2 ZA parser/encoder/decoder heavily, including wrapped register ranges like `{z31.s - z0.s}` and grouped-list canonical printing.
Risks/study notes: this is the densest file in the set and highly brittle to printer or alias-policy changes; it is the main study reference for ZA row-select syntax and grouped operand encodings.
