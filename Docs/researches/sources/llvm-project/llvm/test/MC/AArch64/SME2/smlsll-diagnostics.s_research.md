# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/smlsll-diagnostics.s

Source group: `group-006721-0c628cba9c2e`
Grouped report: `Docs/researches/groups/group-006721-0c628cba9c2e_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smlsll-diagnostics.s`
- Purpose: negative validation coverage for `smlsll`, including SME2+`sme-i16i64` specific rules.
- Key configuration: `not llvm-mc` with `-mattr=+sme2,+sme-i16i64`; `FileCheck` matches detailed operand error text.
- Coverage: malformed vector lists, wrong vector-count diagnostics, invalid restricted indexed registers, invalid `w` selector range, invalid selector offset format, wrong matrix suffix (`.d` expected in the failing sample), and byte-lane bounds (`[0, 15]`).
- Dependencies/integration: assembler/parser diagnostics only; this complements the large positive matrix in `smlsll.s`.
- Risks/study notes: exact message matching is brittle but valuable because the errors encode operand-shape rules, especially the stricter offset-format message for wide accumulators.
