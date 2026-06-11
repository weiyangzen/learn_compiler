# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/smops-diagnostics.s

Source group: `group-006721-0c628cba9c2e`
Grouped report: `Docs/researches/groups/group-006721-0c628cba9c2e_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smops-diagnostics.s`
- Purpose: negative validation coverage for `smops`, parallel to `smopa-diagnostics.s`.
- Key configuration: `not llvm-mc ... -mattr=+sme2`; `FileCheck` verifies exact error wording.
- Coverage: invalid tile, invalid predicate mode, invalid restricted predicate register, invalid matrix suffix, and mismatched source element widths.
- Dependencies/integration: assembler diagnostics for a second SME2 tile opcode variant.
- Risks/study notes: near-duplicate structure with `smopa-diagnostics.s`; useful for ensuring opcode-specific parsing does not accidentally share incorrect validator behavior.
