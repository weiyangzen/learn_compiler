# Research: sources/llvm-project/llvm/test/MC/ARM/directive-arch_extension-fp.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-arch_extension-fp.s`
Purpose: validates `.arch_extension fp`/`nofp` around ARMv8 FP/FPARMv8-only instructions. Important symbols include `vmrs ... mvfr2`, `vsel*`, `vmaxnm/vminnm`, half-precision converts, rounding converts, and `vrint*`; integration is floating-point feature gating by extension directives; risk is breadth with repetitive checks but limited operand diversity.
