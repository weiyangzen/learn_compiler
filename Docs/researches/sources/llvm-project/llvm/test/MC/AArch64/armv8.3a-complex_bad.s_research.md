# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-complex_bad.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-complex_bad.s`
- Purpose: negative operand coverage for complex-number instructions.
- Important symbols/configuration: rejects invalid rotations for `fcmla` (`1/360/-90`) and `fcadd` (must be `90` or `270`), plus out-of-range element lanes.
- Dependencies: dedicated validators for rotation domain and per-shape lane ranges.
- Integration role: ensures errors are semantic and precise, not collapsed into generic invalid-operand diagnostics.
- Risks: wording-sensitive; lane ranges differ by type (`h` vs `s`) and vector width, so validator refactors can break many lines.
- Study notes: `fcadd` has stricter rotation rules than `fcmla`, which is the main semantic distinction captured here.
