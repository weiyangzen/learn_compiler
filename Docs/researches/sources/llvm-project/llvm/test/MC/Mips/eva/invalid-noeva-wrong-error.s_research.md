# Research: sources/llvm-project/llvm/test/MC/Mips/eva/invalid-noeva-wrong-error.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/eva/invalid-noeva-wrong-error.s`
Negative EVA gating test: many EVA-only memory/cache instructions are assembled without `+eva` across multiple CPUs and must report feature-disabled errors, not operand-shape errors. Important instructions include `cachee`, `lbe/lbue/lhe/lhue/lle/lwe`, `lwle/lwre`, `prefe`, `sbe/sce/she/swe`, `swle/swre`. Integration role is diagnostic precedence: feature checks should fire before offset/register validation.
