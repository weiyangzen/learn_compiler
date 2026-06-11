# Research: sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86ELFObjectWriter.cpp

Source group: `group-006611-57bdedbb4b24`
Grouped report: `Docs/researches/groups/group-006611-57bdedbb4b24_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86ELFObjectWriter.cpp`
- Purpose: maps X86 fixups/specifiers to ELF relocation types for x86-32, x86-64, and IAMCU, and decides when relocations must remain symbol-based.
- Important symbols: `X86ELFObjectWriter`, internal relocation-type enums, `getType64`, `getRelocType64`, `getRelocType32`, `getRelocType`, `needsRelocateWithSymbol`.
- Behavior highlights: rewrites certain TLS/GOT-related specifiers into TLS symbol types, distinguishes signed vs unsigned 32-bit relocations, handles relaxable GOTPCREL/GOTTPOFF/TLSDESC variants, and respects `TargetOptions.X86RelaxRelocations` for back-compatibility.
- Integration role: consumed by `createX86ELFObjectWriter`; depends on X86 fixup kinds and X86 MC symbol specifiers to produce final ELF relocation codes.
- Risks/study notes: many unsupported combinations intentionally `reportError` or `llvm_unreachable`; correctness depends on exact pairing of fixup kind, specifier, machine type, and PC-relative state, so new fixups/specifiers must be wired here explicitly.
