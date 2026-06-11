# Research: sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/CMakeLists.txt

Source group: `group-006586-a156cefe5a27`
Grouped report: `Docs/researches/groups/group-006586-a156cefe5a27_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/MCTargetDesc/CMakeLists.txt`
- Purpose: builds SPARC MC-layer support library.
- Important configuration: creates `LLVMSparcDesc` from asm backend, object writer, inst printer, asm info, code emitter, MC target desc, MC expr, and target streamer sources.
- Dependencies/integration: links `MC`, `SparcInfo`, `Support`, `TargetParser`, and adds to the `Sparc` component.
- Study notes: this library is the shared MC substrate for asm parsing, printing, object emission, and disassembly.
