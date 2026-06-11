# Research: sources/llvm-project/llvm/test/MC/Mips/mips-bad-branches.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-bad-branches.s`
- Purpose: exhaustive branch-range/misalignment diagnostics for standard MIPS PC16 branches.
- Important symbols/config: tests `b`, `beq`, `bne`, `bal`, `bgez`, `bgtz`, `blez`, `bltz`, `bgezal`, `bltzal`, `bc1f`, and `bc1t`, with and without `$fcc0`, across near-boundary negative and positive offsets.
- Integration/risk/study notes: this is a diagnostic matrix for branch target checking; good reference for the exact boundary between “misaligned” and “out of range”.
