# Research: sources/llvm-project/llvm/tools/llvm-mca/Views/RegisterFileStatistics.h

Source group: `group-007206-f384fe9a3611`
Grouped report: `Docs/researches/groups/group-007206-f384fe9a3611_research.md`

## `sources/llvm-project/llvm/tools/llvm-mca/Views/RegisterFileStatistics.h`
- Purpose: declares the register-file statistics view and its two internal accumulator structs.
- Important symbols: `RegisterFileUsage` tracks total/max/current mappings; `MoveEliminationInfo` tracks candidate, eliminated, zero-propagating, and per-cycle maxima; `PRFUsage` / `MoveElimInfo` are parallel vectors indexed by register file.
- Dependencies: `MCSubtargetInfo`, `View`, `SmallVector`, and mca `Instruction`.
- Integration role: text-only diagnostics view; `isSerializable()` returns false.
- Risks: no JSON path means downstream consumers cannot obtain this data programmatically without parsing text.
- Study notes: comments document the “default register file at index 0” convention that shapes both constructor sizing and printed output.
