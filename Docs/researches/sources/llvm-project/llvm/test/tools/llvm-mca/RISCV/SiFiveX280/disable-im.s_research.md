# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/disable-im.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/disable-im.s`
- Purpose: checks `-disable-im` behavior, forcing vector ops to ignore per-instruction LMUL modeling and use a fixed/worst-case path.
- Important symbols/config: LMUL directives `M2`, `M1`, `M8` are present, yet all `vadd.vv` ops check as `RThroughput 16.00`.
- Dependencies/integration: depends on command-line option plumbing, not just comment parsing.
- Risks/study notes: this is a mode-switch regression test; if `-disable-im` only partially disables instrumentation, the first two `vadd`s would shrink incorrectly.
