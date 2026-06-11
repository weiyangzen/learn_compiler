# Research: sources/llvm-project/llvm/test/MC/X86/MMX-32.s

Source group: `group-006955-afc0286c05bc`
Grouped report: `Docs/researches/groups/group-006955-afc0286c05bc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/MMX-32.s`
- Purpose: broad 32-bit MMX encoding regression suite.
- Important configuration: `llvm-mc -triple i386-unknown-unknown --show-encoding`.
- Important symbols/patterns: covers `emms`, `maskmovq`, move/store instructions (`movd`, `movq`, `movntq`), arithmetic/logical MMX ops (`padd*`, `psub*`, `pand`, `por`, `pxor`), comparisons, packing/unpacking, shuffles, and shift forms with immediates and MMX operands.
- Dependencies: MMX parser/encoder paths, ModRM/SIB/displacement handling, and FileCheck.
- Integration role: acts as a comprehensive contract for legacy MMX instruction encoding under 32-bit addressing, including memory, register, and immediate forms.
- Risks: like `I86-64.s`, density and repetition make maintenance error-prone; legacy ISA support can also be under-tested elsewhere.
- Study notes: the file is a compact map of MMX opcode families; repeated addressing patterns make it easy to focus on opcode differences between related instructions.
