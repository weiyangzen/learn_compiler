# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/mulx-read-advance.s

Source group: `group-007112-e31957bf56f0`
Grouped report: `Docs/researches/groups/group-007112-e31957bf56f0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/mulx-read-advance.s`
- Purpose: regression for missing read-advance on the implicit `EDX/RDX` input to `MULX` (`PR51494` noted in comments).
- Important configuration: `-timeline -iterations=2`; two isolated regions, one 32-bit and one 64-bit memory-source `MULX`.
- Important symbols/patterns: `mulxl (%rdi), %eax, %edx` and `mulxq (%rdi), %rax, %rdx`. Reusing the implicit high-input register as an explicit destination makes the dependency visible in the next iteration’s timeline.
- Dependencies/integration: focuses on implicit-register dependency handling in the Haswell model for BMI2 instructions.
- Risks: implicit `EDX/RDX` input is easy to omit from dependency logic; the test is sensitive to cross-iteration timing rather than functional semantics.
- Study notes: the 32-bit and 64-bit cases differ in uOp count and port usage, but both show elongated second-iteration waits, which is the signal that the implicit-source dependency is being respected.
