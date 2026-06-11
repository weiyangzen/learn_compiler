# Research: sources/llvm-project/llvm/test/tools/llvm-mca/ARM/m7-int.s

Source group: `group-007063-50375374cba4`
Grouped report: `Docs/researches/groups/group-007063-50375374cba4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/ARM/m7-int.s`
Purpose: broad instruction-table coverage for Cortex-M7 integer/Thumb-2 execution. It exercises ALU, shifts, bitfield ops, barriers, loads/stores, DSP/SIMD-style integer ops, multiply/divide families, sign/zero extension, stack ops, and a few system instructions, then checks exact `llvm-mca` modeling output.

Important configuration/symbols: `RUN:` uses `-mtriple=thumbv7-m.main-none-none-eabi -mcpu=cortex-m7 -instruction-tables`. The local label `next:` supports the literal-addressing `ldrd ... next` case. Several lines are commented out (`#...`) to exclude directives or encodings not intended for this check. Resource inventory includes `M7UnitALU`, `M7UnitMAC`, `M7UnitSIMD`, `M7UnitShift1/2`, `M7UnitLoadH/L`, and `M7UnitStore`.

Dependencies/integration role: this is a high-surface regression test for the Cortex-M7 machine model, assembler canonicalization, and `llvm-mca` table formatting. It verifies not just latencies/throughputs, but `MayLoad`, `MayStore`, and `HasSideEffects` flags for barriers, exclusives, stack ops, wait instructions, and table branches.

Risks: extremely sensitive to any scheduler-model tweak or instruction pretty-print normalization. Many inputs check canonicalized outputs instead of source spellings, e.g. `adr` becomes `adr.w`, some `pop`/`push` aliases become equivalent `ldr`/`str`, and PC-relative loads are rendered explicitly. Study notes: simple integer ALU ops are mostly `1` uOp, latency `1`, throughput `0.50`; shifted forms typically raise throughput to `1.00` and consume shift units; `sdiv`/`udiv` are `2` uOps with latency `7`; many DSP/SIMD integer ops route through `M7UnitSIMD`; memory instructions consistently split pressure across `LoadH/LoadL` or `Store`.
