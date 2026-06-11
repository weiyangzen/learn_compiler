# Research: sources/llvm-project/llvm/test/MC/X86/PREFETCH-32.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/PREFETCH-32.s`
- Purpose: checks 32-bit encodings for software prefetch families: `prefetch`, `prefetchnta`, `prefetcht0/1/2`, `prefetchw`, `prefetchwt1`.
- Important coverage: absolute disp32, base-only, base+index, base+index*4, positive and negative displacements; opcode-group selector differences are encoded in ModRM.
- Integration role and risks: good map of how LLVM spells older and newer prefetch mnemonics. Visible risk: the `prefetchwt1 64(%edx,%eax)` `CHECK` line is malformed/incomplete, so that case may be weakly asserted or fail unexpectedly depending on FileCheck behavior.
