# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/smopa-diagnostics.s

Source group: `group-006721-0c628cba9c2e`
Grouped report: `Docs/researches/groups/group-006721-0c628cba9c2e_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smopa-diagnostics.s`
- Purpose: negative validation tests for `smopa`.
- Key configuration: `not llvm-mc ... -mattr=+sme2`; checks both diagnostic text and echoed source line.
- Coverage: invalid tile operand (`za8.s`), invalid predicate mode (`p0/z`), restricted predicate register range (`p0..p7` only), invalid matrix suffix (`za[0-3].s` expected), and mixed vector element widths.
- Dependencies/integration: assembler-side operand checks for SME2 tile outer-product syntax.
- Risks/study notes: small but targeted; it documents the narrow tile range and predicate restrictions more clearly than the positive file does.
