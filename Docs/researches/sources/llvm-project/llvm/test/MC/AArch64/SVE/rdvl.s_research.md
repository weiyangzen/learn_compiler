# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/rdvl.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/rdvl.s`
Positive test for `rdvl`; it covers zero, positive max, negative min, and `xzr` destination cases with `sve or sme` gating and unknown disassembly fallback. It integrates as one of the few scalar SVE/SME instructions in the set; study note: printed immediates are forced decimal via `--no-print-imm-hex`.
