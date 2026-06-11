# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512bitalg.s

Source group: `group-007106-b750fc77fd19`
Grouped report: `Docs/researches/groups/group-007106-b750fc77fd19_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512bitalg.s`
Purpose: regression coverage for full-width AVX-512 BITALG instructions on the generic X86 model. It verifies `llvm-mca` output for `vpopcntb`, `vpopcntw`, and `vpshufbitqmb` in ZMM width.

Important symbols/configuration: the test uses register and memory forms, plus mask/zero-mask variants for `vpopcnt*`, and masked/unmasked forms for `vpshufbitqmb`. Checks assert `vpopcnt*` as `1` uOp / `1` latency / `0.50` throughput for register inputs and `2` uOps / `8` latency for loads; `vpshufbitqmb` is modeled as `1` uOp / `5` latency / `1.00` throughput, or `2` uOps / `12` latency with a memory operand. Resource use is concentrated on `SBPort1+SBPort5` for `vpopcnt*` and `SBPort0` for `vpshufbitqmb`, with memory forms adding `SBPort23`.

Dependencies/integration role: depends on `llvm-mca`, the X86 assembler/parser, and the generic resource model. It serves as a narrow regression test for BITALG instruction-table entries and port mapping.

Risks: coverage is intentionally small and only exercises ZMM width here, so regressions specific to VL encodings are left to the companion file. Because the checks pin exact latencies and port splits, even benign scheduling-tune changes will require bulk regeneration.

Study notes: the masked and `{z}` variants are expected to be performance-identical to plain register forms in this model; that is a useful clue when reviewing later scheduler changes.
