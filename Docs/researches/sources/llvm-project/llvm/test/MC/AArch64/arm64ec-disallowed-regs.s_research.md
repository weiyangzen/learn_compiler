# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64ec-disallowed-regs.s

Source group: `group-006745-d0abbcdc5857`
Grouped report: `Docs/researches/groups/group-006745-d0abbcdc5857_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64ec-disallowed-regs.s`
- Purpose: warning-only diagnostic suite for registers disallowed under the Windows ARM64EC ABI.
- Important symbols/config: runs once as `arm64ec-pc-windows-msvc` expecting warnings and once as plain `aarch64-windows-msvc` expecting none; samples forbidden GPRs (`x13/x14/x23/x24/x28` and `w*`) and SIMD registers (`v16`-`v31`) through many operand spellings.
- Dependencies: ARM64EC target-specific register policy, register-name canonicalization across `x/w/b/h/d/q/v` views, and warning emission without blocking assembly.
- Integration role: enforces ABI register restrictions at assembly time for mixed-ABI Windows targets.
- Risks: warnings are textual and operand-form sensitive; does not verify object emission or runtime calling-convention correctness.
- Study notes: the checks intentionally mention different register classes (`D16`, `Q17`, `B17`) depending on how the same architectural register is referenced in the instruction.
