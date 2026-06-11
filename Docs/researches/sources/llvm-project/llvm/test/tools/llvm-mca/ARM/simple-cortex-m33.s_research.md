# Research: sources/llvm-project/llvm/test/tools/llvm-mca/ARM/simple-cortex-m33.s

Source group: `group-007065-d556e715738f`
Grouped report: `Docs/researches/groups/group-007065-d556e715738f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/ARM/simple-cortex-m33.s`
- Purpose: minimal Cortex-M33 smoke test for `llvm-mca` instruction-table output on two Thumb scalar instructions.
- Important visible checks: `sub sp, #4` and `add r2, sp, #4` are both `1` uOp, latency `1`, throughput `1.00`; only one resource, `M4Unit`, is printed, with pressure `1.00` per instruction.
- Integration/risk/study notes: this mostly guards basic target selection, formatting, and a trivial scheduler model path. Coverage is intentionally tiny, so it will catch gross regressions but not subtle M33 scheduling issues.
