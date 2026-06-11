# Research: sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsAsmBackend.cpp

Source group: `group-006529-d6b735219a11`
Grouped report: `Docs/researches/groups/group-006529-d6b735219a11_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsAsmBackend.cpp`
- Implements the MIPS `MCAsmBackend`: fixup value adjustment, relocation forcing, fixup application, fixup-name parsing, fixup metadata tables, object-writer creation, and NOP emission.
- `adjustFixupValue()` is the core relocation encoding policy. It handles masking, HI/LO carry rules, branch scaling, PC-relative biasing, microMIPS branch encodings, range checking, and emits user-facing assembler errors via `MCContext::reportError`.
- `applyFixup()` combines relocation decisions with endianness-aware byte patching. It has special little-endian microMIPS byte-order handling (`needsMMLEByteOrder`, `calculateMMLEIndex`) because halfwords are stored differently from standard MIPS LE.
- `getFixupKind()` maps relocation names to `MCFixupKind`; `getFixupKindInfo()` provides bit offsets/sizes via parallel big-endian and little-endian tables that must stay synchronized with `MipsFixupKinds.h`.
- `createMipsAsmBackend()` chooses Windows COFF vs ELF backend and derives `IsN32` from `MipsABIInfo`.
- Risks: fixup tables are highly order-sensitive and ABI-sensitive; any mismatch with `MipsFixupKinds.h` or emitter fixup creation will corrupt object encoding. `writeNopData()` currently emits zeros unconditionally, with a FIXME noting 16-bit instruction mode is not specially handled.
- Study note: this file is the best place to trace how MC fixups become on-disk bitfields.
