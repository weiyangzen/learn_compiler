# Research: sources/llvm-project/llvm/test/tools/llvm-mca/ARM/m4-ldr-str-w.s

Source group: `group-007061-a4e4e1a374a2`
Grouped report: `Docs/researches/groups/group-007061-a4e4e1a374a2_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/ARM/m4-ldr-str-w.s`
Purpose: targeted regression for Cortex-M4 writeback forms of `.w` load/store instructions.

Important symbols/configuration: the `RUN` line uses `llvm-mca -mtriple thumbv7m-none-eabi -mcpu=cortex-m4`; the body is only pre/post-indexed `.w` `str/strb/strh/ldr/ldrb/ldrh/ldrsb/ldrsh`. The `CHECK` block asserts full-run totals (`1600` instructions over `100` iterations, `2601` cycles, `Block RThroughput: 16.0`) and per-instruction table entries.

Dependencies: same core test stack as the other ARM `llvm-mca` tests, but this one is narrowly dependent on correct parser/scheduler handling for writeback addressing modes.

Integration role: isolates a historically error-prone encoding class so changes in writeback lowering or load/store modeling are easy to detect without noise from unrelated instructions.

Risks: because the file is small and specific, any change in how `.w` writeback forms are printed or aliased will fail the whole test immediately. It also assumes these forms remain one-uOp ops with store latency `1` and load latency `2`.

Study notes: this is the cleanest file for comparing store vs load treatment on M4: stores are `MayStore` with latency `1`; loads are `MayLoad` with latency `2`; all consume the single `M4Unit`.
