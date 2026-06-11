# Research: sources/llvm-project/llvm/tools/llvm-mca/Views/InstructionInfoView.h

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-mca/Views/InstructionInfoView.h`
- Purpose: declares the instruction-info view and its storage for computed per-instruction metadata.
- Important symbols: `InstructionInfoViewData` holds uops, latency, bypass, optional reciprocal throughput, load/store/side-effect flags, opcode name, and formatted resource string; constructor wires in `MCInstrInfo`, `CodeEmitter`, lowered `Instruction` objects, barrier/full-info/encoding toggles, and instrumentation mappings.
- Dependencies: extends `InstructionView`; depends on `CodeEmitter`, `CustomBehaviour` instrumentation types, `MCInstrInfo`, `MCInstPrinter`, and `DenseMap<const MCInst*, SmallVector<Instrument*>>`.
- Integration role: bridges parsed `MCInst` source to lowered `mca::Instruction` plus instrumentation-aware scheduling-class selection.
- Risks: stores `ArrayRef<UniqueInst>` and references to instrumentation maps owned elsewhere, so lifetime must outlive the view. `RThroughput` defaults to `0.0` inside an `optional`, so callers must distinguish “missing” from literal zero carefully.
- Study notes: the view is one of the few places where raw MC-layer instruction descriptions and lowered mca-layer instructions are both consulted.
