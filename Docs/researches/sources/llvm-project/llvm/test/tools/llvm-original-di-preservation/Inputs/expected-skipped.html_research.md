# Research: sources/llvm-project/llvm/test/tools/llvm-original-di-preservation/Inputs/expected-skipped.html

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-original-di-preservation/Inputs/expected-skipped.html`
Golden HTML for a mixed case with one location bug and multiple variable-location bugs across several source files and passes. Key configuration points are pass labels like `Simplify the CFG` and `Combine redundant instructions`, explicit `drop` actions, and “No bugs found” placeholders for SP bugs. It integrates as a regression fixture for skipped/filtered debug-location preservation reporting; risk is high brittleness around table structure and exact textual pass names.
