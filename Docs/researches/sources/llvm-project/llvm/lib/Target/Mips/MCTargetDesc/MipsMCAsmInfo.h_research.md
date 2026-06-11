# Research: sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsMCAsmInfo.h

Source group: `group-006529-d6b735219a11`
Grouped report: `Docs/researches/groups/group-006529-d6b735219a11_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsMCAsmInfo.h`
- Declares ELF/COFF asm-info subclasses and the MIPS `Specifier` enum used inside `MCSpecifierExpr`.
- `Specifier` values cover call, GOT, TLS, GP-relative, HI/LO/HIGHER/HIGHEST, negation, and PC-relative forms, plus `S_Special` for internal handling.
- Integration role: shared header for parser/emitter/backend code that needs a typed relocation-specifier vocabulary.
- Study note: `Specifier` numbering starts at `FirstTargetFixupKind`, aligning this namespace with fixup-oriented infrastructure.
