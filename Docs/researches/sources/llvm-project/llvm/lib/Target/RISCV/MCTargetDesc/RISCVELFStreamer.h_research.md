# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVELFStreamer.h

Source group: `group-006561-6774a3f0944b`
Grouped report: `Docs/researches/groups/group-006561-6774a3f0944b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVELFStreamer.h`
Declares the ELF streamer pair. `RISCVELFStreamer` extends `MCELFStreamer` with mapping-symbol state (`LastEMS`, `MappingSymbolArch`, `LastEmittedArchInSection`), while `RISCVTargetELFStreamer` extends `RISCVTargetStreamer` with ABI/attribute/ISA-string tracking and `.option push/pop` state via `ArchStringStack`. Integration is straightforward: the target streamer manages policy/attributes, the concrete ELF streamer manages emitted section/symbol state. Main risk is state duplication across the two classes; callers must use `setArchString`/`setMappingSymbolArch` consistently or mapping symbol output will drift.
