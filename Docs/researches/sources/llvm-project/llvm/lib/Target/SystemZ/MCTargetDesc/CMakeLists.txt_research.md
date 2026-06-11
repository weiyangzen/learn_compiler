# Research: sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/CMakeLists.txt

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/CMakeLists.txt`
Purpose: build rule for SystemZ MC target-description support.

Important symbols/configuration: builds `LLVMSystemZDesc` from object writers, asm printers/streamers, asm backend, code emitter, and target descriptor sources; links `CodeGenTypes`, `MC`, `Support`, and `SystemZInfo`.

Dependencies/integration: this is the MC-side descriptor library consumed by parser/disassembler/emitter paths.

Risks: build-only metadata.

Study notes: shows object writing, printing, encoding, and streamer support all live under `MCTargetDesc`.
