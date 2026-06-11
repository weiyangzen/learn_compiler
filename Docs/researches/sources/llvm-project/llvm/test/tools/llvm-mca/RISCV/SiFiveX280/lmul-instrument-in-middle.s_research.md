# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/lmul-instrument-in-middle.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/lmul-instrument-in-middle.s`
- Purpose: verifies LMUL comments can change analysis state after earlier uninstrumented instructions.
- Important symbols/config: first `vadd.vv` has worst-case `16.00`; after `vsetvli` + `# ... MF8`, second `vadd.vv` drops to `1.00`.
- Dependencies/integration: depends on default-fallback policy when no LMUL instrument is active, and on state changes taking effect only for following instructions.
- Risks/study notes: good study case for default-vs-explicit behavior; first instruction intentionally proves `vsetvli` alone is not enough for llvm-mca’s instrumented X280 model.
