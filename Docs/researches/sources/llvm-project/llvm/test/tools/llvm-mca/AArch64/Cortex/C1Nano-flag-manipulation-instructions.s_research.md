# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-flag-manipulation-instructions.s

Source group: `group-007022-81655283fc2e`
Grouped report: `Docs/researches/groups/group-007022-81655283fc2e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Nano-flag-manipulation-instructions.s`
- Purpose: checks C1 Nano modeling for AArch64 flag/NZCV-manipulation instructions (`setf8`, `setf16`, `rmif`, `cfinv`, `axflag`, `xaflag`).
- Configuration: `llvm-mca -instruction-tables` reads `../Inputs/flag-manipulation-instructions.s`; the inline mnemonics in this file are documentary, not the stdin consumed by the RUN line.
- Important symbols: all listed instructions are marked `HasSideEffects (U)`, which is the key semantic distinction here; all pressure lands on `C1NanoUnitALU0/1`, split evenly.
- Integration role: protects the scheduler model for flag-producing/flag-transforming instructions and ensures they are not treated as ordinary pure ALU ops.
- Risks: coverage is narrow and table-driven; if side-effect marking or ALU resource accounting changes, this test will fail even when encoding/parsing still works.
- Study notes: `rmif` is modeled as the cheapest (`Latency 1`, `RThroughput 1.00`), while the others are slower or lower-throughput but still plain dual-ALU consumers.
