# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVTargetStreamer.h

Source group: `group-006561-6774a3f0944b`
Grouped report: `Docs/researches/groups/group-006561-6774a3f0944b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVTargetStreamer.h`
Declares the target-streamer abstraction shared by ELF and textual asm output. It defines `RISCVOptionArchArg{Type,Value}`, stores ABI/RVC/TSO state, exposes virtual hooks for `.option` directives, attributes, reset, and `setArchString`, and declares `RISCVTargetAsmStreamer`. Integration role is directive/attribute plumbing between parser/asm printer and concrete streamers. Study note: many methods are intentionally no-ops in the base class, so behavior depends heavily on whether the active streamer is ELF, asm text, or null.
