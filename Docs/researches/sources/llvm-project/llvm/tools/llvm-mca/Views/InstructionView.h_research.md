# Research: sources/llvm-project/llvm/tools/llvm-mca/Views/InstructionView.h

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-mca/Views/InstructionView.h`
- Purpose: declares the abstract base for views that need source instruction context plus an instruction printer.
- Important symbols: stores `STI`, `MCIP`, source `ArrayRef<MCInst>`, and mutable print buffers; exposes `printInstructionString()`, `getSubTargetInfo()`, `getInstPrinter()`, `getSource()`, and a default `toJSON()`.
- Dependencies: derives from `llvm::mca::View`; includes `llvm/Support/JSON.h`.
- Integration role: central convenience layer under several llvm-mca views; `llvm-mca.cpp` also adds a raw `InstructionView` directly when JSON output is requested.
- Risks: base `printView()` is a no-op, so subclasses must override it for text output. Like the `.cpp`, string lifetime is ephemeral.
- Study notes: this class is purely about source-facing presentation; it does not own simulation data structures.
