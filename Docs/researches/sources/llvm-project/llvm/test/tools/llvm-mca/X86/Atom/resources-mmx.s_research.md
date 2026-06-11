# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Atom/resources-mmx.s

Source group: `group-007086-589ef5f18ed2`
Grouped report: `Docs/researches/groups/group-007086-589ef5f18ed2_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Atom/resources-mmx.s`
- Purpose: broad MMX instruction-table regression for Atom, covering `emms`, MMX/GPR moves, packed arithmetic, compares, multiplies, shifts, unpacks, and logical ops.
- Important symbols/data: `emms` is flagged `HasSideEffects (U)` and has higher cost; most basic packed ALU ops are `1` uop with register throughput `0.50` or `1.00`, while memory-source versions usually become throughput `1.00` with `MayLoad`.
- Notable instruction classes: variable-count shifts (`psll*`, `psrl*`, `psra*`) differentiate immediate, MMX-register, and memory forms with `1`, `2`, and `3` uops respectively; MMX-to-GPR moves like `movd %mm0, %ecx` and `movq %mm0, %rcx` are relatively expensive.
- Integration role: guards Atom’s MMX scheduling/resource data and mixed-domain move modeling; checked resource pressure shows many ops on Port0 only, with some balanced Port0/Port1 execution for common packed ALU instructions.
- Risks/study notes: good opcode breadth, but it does not test x87/MMX interaction beyond `emms`, and the file is table-centric rather than behavior-centric.
