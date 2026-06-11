# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cpy.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cpy.s`
Positive test showing `cpy` disassembles canonically as `mov` for scalar-register, scalar-element, and immediate forms, including modulo-style negative-immediate reinterpretations and permissive `/m` predicates up to `p15`. Integration role: guards aliasing, immediate normalization, and MOVPRFX-compatible sequences that should remain legal.
