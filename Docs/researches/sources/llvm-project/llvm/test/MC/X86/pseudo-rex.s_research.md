# Research: sources/llvm-project/llvm/test/MC/X86/pseudo-rex.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/pseudo-rex.s`
Purpose: verifies the `{rex}` pseudo-prefix can be requested explicitly and survives before instructions that do not otherwise need REX. Important examples: `{rex} addl %ebx, %ecx` and `{rex} popcnt %edi,%esi`. Integration role: parser/prefix-emitter support for explicit pseudo prefixes; risk is prefix dropping or reordering around mandatory prefixes like `f3`.
