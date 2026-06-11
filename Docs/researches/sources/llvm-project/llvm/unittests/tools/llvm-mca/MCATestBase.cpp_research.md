# Research: sources/llvm-project/llvm/unittests/tools/llvm-mca/MCATestBase.cpp

Source group: `group-007272-7beead384e4c`
Grouped report: `Docs/researches/groups/group-007272-7beead384e4c_research.md`

## `sources/llvm-project/llvm/unittests/tools/llvm-mca/MCATestBase.cpp`
- Implements reusable MCA test setup: builds MC target objects, printers, context, and a `runBaselineMCA` helper that lowers `MCInst`s into MCA instructions, runs a pipeline, and serializes view JSON.
- Important symbols: `mca::Context`, `InstrumentManager`, `InstrBuilder`, `CircularSourceMgr`, `CustomBehaviour`, `PipelineOptions`, and default `SummaryView`.
- Integration role: baseline oracle for incremental-MCA tests. Risk points are error-path handling around `InstructionError<MCInst>` and close emulation of `llvm-mca` tool behavior, which makes this a high-value compatibility scaffold.
