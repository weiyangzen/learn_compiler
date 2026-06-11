# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Olympus/zero-mov-idioms.s

Source group: `group-007058-08301ebe93ae`
Grouped report: `Docs/researches/groups/group-007058-08301ebe93ae_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Olympus/zero-mov-idioms.s`

- Purpose: checks that Olympus models zeroing and simple move idioms as zero-cost/renamed operations in `llvm-mca`.
- Important symbols: scalar zero moves (`mov x1, #0`, `mov x1, xzr`, `mov w1, #0`, `mov w1, wzr`), FP zero moves (`fmov` from zero registers), vector zero materialization (`movi`), and ordinary register copies (`mov w1, w2`, `mov x1, x2`).
- Dependencies/config: `llvm-mca -mtriple=aarch64 -mcpu=olympus -instruction-tables`; checks assert `#uOps=0`, `Latency=0`, `RThroughput=0.00`, and no resource pressure for every instruction.
- Integration role: validates backend modeling of move elimination / zero idiom recognition, not instruction semantics.
- Risks: if opcode lowering or alias printing changes, the file may still be semantically correct but fail textual checks. The broad claim here is strong: even plain register-to-register `mov` is expected to consume no modeled resources.
- Study notes: the key output is absence of pressure everywhere. This file complements the heavy memory tests by showing the opposite case: instructions that should disappear into rename/zero infrastructure in the machine model.
