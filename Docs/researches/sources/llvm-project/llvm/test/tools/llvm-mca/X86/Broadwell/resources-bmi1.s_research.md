# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-bmi1.s

Source group: `group-007096-d8e0de150692`
Grouped report: `Docs/researches/groups/group-007096-d8e0de150692_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-bmi1.s`
Purpose: Narrow Broadwell `llvm-mca` regression test for BMI1 scalar integer instructions, covering both register and memory-source forms in 16/32/64-bit variants where applicable.

Important symbols/configuration:
- Uses the same `llvm-mca`/`FileCheck` harness and Broadwell resource table.
- Covered instructions: `andn`, `bextr`, `blsi`, `blsmsk`, `blsr`, and `tzcnt`.
- Output checks use canonical suffixed mnemonics (`andnl`, `andnq`, `bextrl`, `tzcntw`, etc.), which validates mnemonic normalization as well as scheduling data.
- `tzcnt` is the main higher-latency case here; most other BMI1 ops are cheap integer instructions.

Dependencies/integration role:
- Depends on Broadwell integer-port modeling, especially port allocation for bit-manipulation ops.
- Serves as focused regression coverage for scalar BMI1 scheduling apart from the much larger AVX tests.
- Validates that memory-source forms correctly add load behavior and extra latency.

Risks:
- Because the file is small, each expected number carries a lot of weight; a single scheduling-model change will fail a large fraction of the file.
- `bextr` uses more uOps/resources than the simpler BMI1 instructions, so it is the most likely place for model drift.
- Canonical suffix printing means failures may reflect printer naming changes, not just execution modeling.

Study notes:
- Broadwell models `andn/blsi/blsmsk/blsr` as cheap 1-uOp integer ops; memory variants mainly add load-port pressure.
- `bextr` is materially heavier than the other BMI1 instructions.
- `tzcnt` is latency-oriented rather than throughput-heavy: 3-cycle register latency, 8-cycle memory latency in this model.
