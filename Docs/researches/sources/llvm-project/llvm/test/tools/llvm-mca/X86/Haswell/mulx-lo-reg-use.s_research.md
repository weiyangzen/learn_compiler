# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/mulx-lo-reg-use.s

Source group: `group-007112-e31957bf56f0`
Grouped report: `Docs/researches/groups/group-007112-e31957bf56f0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/mulx-lo-reg-use.s`
- Purpose: Haswell regression for register-source `MULX` low-result dependency behavior.
- Important configuration: `-timeline -iterations=2`; two separate code regions compare 32-bit and 64-bit `MULX` with register operands only.
- Important symbols/patterns: `mulxl %eax, %eax, %ecx` and `mulxq %rax, %rax, %rcx`; no explicit consumer instruction is needed because back-to-back iterations expose the loop-carried dependency on the reused low-result register.
- Dependencies/integration: validates `llvm-mca`’s treatment of register reuse and low-result availability for BMI2 multiplies on Haswell.
- Risks: subtle because the only dynamic effect is cross-iteration scheduling; width differences again matter (`4` uOps for `mulxl`, `3` for `mulxq`).
- Study notes: both variants reach the same checked total cycles and block throughput, but resource usage differs, which is useful when comparing 32-bit and 64-bit model decompositions.
