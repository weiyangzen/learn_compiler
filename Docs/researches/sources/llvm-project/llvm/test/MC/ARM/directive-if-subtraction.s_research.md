# Research: sources/llvm-project/llvm/test/MC/ARM/directive-if-subtraction.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/directive-if-subtraction.s`
Purpose: tests `.if` subtraction expressions involving labels across MCDataFragment boundaries and post-layout/non-absolute expressions. Important symbols are repeated local label `9997`, `.arch_extension sec` fragment splits, `.align`, `.space`, `.ltorg`, and external branches; integration is assembler expression evaluation rules after layout; risk is subtle and toolchain-sensitive, making this a strong study file for absolute-vs-relocatable expressions.
