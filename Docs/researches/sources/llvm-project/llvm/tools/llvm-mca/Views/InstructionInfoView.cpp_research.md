# Research: sources/llvm-project/llvm/tools/llvm-mca/Views/InstructionInfoView.cpp

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-mca/Views/InstructionInfoView.cpp`
- Purpose: prints per-instruction static scheduling/encoding metadata and exports a reduced JSON form of the same data.
- Important symbols: `getComment()` extracts inline `/* ... */` or `//...` comments from `MCInst::getLoc()` source text; `collectData()` resolves variant sched classes, computes micro-ops/latency/throughput/load-store flags, optional bypass/resource/opcode fields, and uses `InstrumentManager` when instruments override scheduling; `printView()` builds a columnar table with optional full-info, barrier, and encoding columns.
- Dependencies: `MCInstrInfo`, `MCSubtargetInfo`, `MCSchedModel`, `CodeEmitter`, `Instruction`, `InstrumentManager`, `enumerate/zip`, `formatted_raw_ostream`, and JSON support.
- Integration role: shared between instruction-table mode and normal simulation mode; in table mode it can print richer resource/bypass/opcode detail.
- Risks: comment parsing is intentionally narrow and tied to source-location strings; `#` comments are explicitly unsupported. JSON omits several text-only fields such as resources, opcode name, encodings, and barrier markers.
- Study notes: latency is adjusted twice in different modes: base latency adds forwarding delay, while `Bypass` subtracts bypass delay for the full-info table.
