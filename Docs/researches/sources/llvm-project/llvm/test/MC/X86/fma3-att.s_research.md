# Research: sources/llvm-project/llvm/test/MC/X86/fma3-att.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/fma3-att.s`
Purpose: extensive AT&T encoding matrix for FMA3 instructions. Important symbols/config: `vfmadd*`, `vfmsub*`, `vfnmadd*`, `vfnmsub*`, plus addsub/subadd variants, each in `132/213/231` orderings, XMM/YMM sizes, and reg/mem forms. Integration role: stresses VEX encoding, lane-size selection, and three-operand ordering in the MC encoder; risk/study note: large surface area but still encode-only and AT&T-only.
