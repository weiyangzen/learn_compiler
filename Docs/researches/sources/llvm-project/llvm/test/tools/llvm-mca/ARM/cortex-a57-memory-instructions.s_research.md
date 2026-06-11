# Research: sources/llvm-project/llvm/test/tools/llvm-mca/ARM/cortex-a57-memory-instructions.s

Source group: `group-007059-27c0757fc52c`
Grouped report: `Docs/researches/groups/group-007059-27c0757fc52c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/ARM/cortex-a57-memory-instructions.s`
Purpose: a Cortex-A57 instruction-table test specialized for memory operations and addressing modes.

Important symbols/configuration: `RUN` uses `-mtriple=armv8 -mcpu=cortex-a57 -instruction-tables`. The body covers prefetches (`pld`, `pldw`), scalar loads/stores of varying widths, sign-extending loads, `ldrd/strd`, privileged/translating forms (`ldrbt`, `ldrsbt`, `strbt`, `ldrht`, `ldrsh*`, `strht`), and many `ldm` forms. Checks assert exact uOps/latency/throughput and A57 resource pressure.

Dependencies: depends on ARM assembler syntax for many addressing variants, LLVM’s Cortex-A57 memory scheduling model, `llvm-mca`, and `FileCheck`.

Integration role: validates how `llvm-mca` decomposes addressing complexity into extra uOps and how it charges work to load (`A57UnitL`) and store (`A57UnitS`) paths, with extra integer-unit pressure for writeback or complex indexed forms.

Risks: dense coverage makes it sensitive to any retuning of address-generation cost. Some cases intentionally distinguish nearly identical spellings (`[r8], #0`, `[r8], #-0`, different `ldm` register lists), so normalization changes could cause surprising failures.

Study notes: the useful pattern is that simple loads/stores stay at 1 uOp on load/store units, while writeback, negative/shifted indexed forms, and multi-register transfers add integer-side work. The `ldm` lines are especially informative for how register-list shape changes uOp count and total throughput.
