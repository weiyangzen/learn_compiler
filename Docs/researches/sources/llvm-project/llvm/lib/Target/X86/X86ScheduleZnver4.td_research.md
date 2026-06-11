# Research: sources/llvm-project/llvm/lib/Target/X86/X86ScheduleZnver4.td

Source group: `group-006634-8dfdd28506f1`
Grouped report: `Docs/researches/groups/group-006634-8dfdd28506f1_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86ScheduleZnver4.td`
Purpose: Zen 4 scheduling model, extending the Zen 3 structure to larger queues/register files and AVX-512/ZMM/opmask coverage.

Important symbols/configuration: `Znver4Model` keeps `IssueWidth = 6` but increases `MicroOpBufferSize = 320`, `LoopMicroOpBufferSize = 108`, `HighLatency = 13`, and `CompleteModel = 1`. `Zn4RCU` retires up to 9 macro-ops/cycle. Integer-side resources mirror Zen 3 with larger `Zn4IntegerPRF = 224`; FP-side resources add a 512-bit vector PRF (`Zn4FpPRF` over `VR64/128/256/512`) and ZMM-aware helper classes (`Zn4WriteResZMM`, `Zn4WriteResZMMPair`). New groups such as `Zn4FPOpMask01`/`Zn4FPOpMask4` and many regex-based `InstRW` blocks cover AVX-512 families like opmask moves, `VFIXUPIMM`, `VRANGE`, `SCALE/REDUCE`, BF16 dot-product, conflict/test/permute instructions, and ZMM zero idioms.

Dependencies/integration: structurally follows the Zen 3 file, so it plugs into the same X86 scheduling infrastructure. The added ZMM write classes and opmask-specific `InstRW` rules are the main integration difference for EVEX/AVX-512-capable subtargets.

Risks: the file is much more regex-heavy, so instruction-name drift is a maintenance hazard. There is at least one visible wiring risk: `Zn4WriteVZeroIdiomALUZ` is defined, but the following `InstRW` uses `Zn4WriteVZeroIdiomALUY`, which looks like a likely ZMM scheduling typo. Some ZMM moves also reuse non-ZMM helper classes, which reduces width-specific clarity even if behavior is intentionally zero-latency.

Study notes: read this as “Zen 3 plus AVX-512.” The most useful anchors are the new ZMM helper classes, opmask resource groups, and the AVX-512 regex blocks near the bottom; those are where Zen 4 diverges most from Zen 3.
