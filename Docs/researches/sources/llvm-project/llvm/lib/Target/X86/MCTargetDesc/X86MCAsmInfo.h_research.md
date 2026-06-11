# Research: sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86MCAsmInfo.h

Source group: `group-006612-6502ec9a3c48`
Grouped report: `Docs/researches/groups/group-006612-6502ec9a3c48_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86MCAsmInfo.h`
Purpose: declarations for X86-specific `MCAsmInfo` subclasses and X86 target-expression specifier enums.

Important symbols/configuration:
- Declares `X86MCAsmInfoDarwin`, `X86_64MCAsmInfoDarwin`, `X86ELFMCAsmInfo`, `X86MCAsmInfoMicrosoft`, `X86MCAsmInfoMicrosoftMASM`, `X86MCAsmInfoGNUCOFF`.
- `namespace X86` enum defines specifiers like `S_GOT`, `S_GOTPCREL`, `S_TLSCALL`, `S_TLVP`, `S_COFF_SECREL`.

Dependencies:
- Includes `X86MCExpr.h` plus MC asm-info base headers.

Integration role:
- Shared type/specifier definitions used by asm info, code emitter, and object writers.

Risks:
- Specifier numbering starts at `MCSymbolRefExpr::FirstTargetSpecifier`; stability matters across parser/emitter/object-writer layers.

Study notes:
- This header is the canonical list of X86 target relocation/modifier spellings represented in MC expressions.
