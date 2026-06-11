# Research: sources/llvm-project/llvm/test/MC/ARM/move-banked-regs.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/move-banked-regs.s`
Purpose: extensive positive coverage for `mrs`/`msr` banked-register syntax under the virtualization extension. Important configuration is `-mattr=virtualization` for ARM and Thumb; symbols cover user, fiq, irq, svc, abt, und, mon, hyp banked GPRs and `SPSR_*`/`ELR_hyp`. Integration role is parser and encoder support for architectural banked register moves; risk is table-driven numbering mistakes because many names map to compact encoded indices.
