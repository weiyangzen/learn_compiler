# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaDSPInstrInfo.td

Source group: `group-006638-de478572a993`
Grouped report: `Docs/researches/groups/group-006638-de478572a993_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaDSPInstrInfo.td`
- Purpose: declarative DSP/MAC16 instruction set extension definitions.
- Important symbols/config: families for `UMUL_*`, `MUL_*`, `MULA_*`, `MULS_*`, load-combine forms like `MULA_DA_*_LDINC/LDDEC`, and plain `LDINC`/`LDDEC`. Most require `HasMAC16`.
- Dependencies: builds on generic format classes like `RRR_Inst` and register classes such as `AR`, `MR`, `MR01`, `MR23`, plus special defs/uses of `M1`, `M2`, `ACCLO`, `ACCHI`.
- Integration role: extends the instruction set available to instruction selection/assembly when the MAC16 feature is enabled.
- Risks: many instructions define accumulator side effects explicitly; wrong `Uses`/`Defs` would silently miscompile around accumulator liveness. Some operands are encoded by manually packing bitfields (`r`, `t`) rather than by direct operand mapping.
- Study notes: compare the `*_AA`, `*_AD`, `*_DA`, `*_DD` families to understand operand-lane encoding and accumulator dependence.
