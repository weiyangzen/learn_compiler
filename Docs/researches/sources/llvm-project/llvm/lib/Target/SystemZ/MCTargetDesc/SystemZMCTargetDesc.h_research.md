# Research: sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZMCTargetDesc.h

Source group: `group-006589-62c8556cdaf6`
Grouped report: `Docs/researches/groups/group-006589-62c8556cdaf6_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZMCTargetDesc.h`
Purpose: public MC-layer declarations for SystemZ target description helpers. Important symbols: ABI stack constants, architectural register mapping arrays, conversion helpers (`getRegAsGR64`, etc.), and factory declarations for code emitter/backend/object writers. Dependencies/integration: included widely across asm printer, lowering, and MC code to normalize register-class conversions and access generated enum definitions. Risks/study notes: `getFirstReg`-based remapping is foundational for many “reinterpret register class” transforms in the backend.
