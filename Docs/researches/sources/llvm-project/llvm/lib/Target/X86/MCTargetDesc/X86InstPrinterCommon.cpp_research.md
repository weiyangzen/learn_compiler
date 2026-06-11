# Research: sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86InstPrinterCommon.cpp

Source group: `group-006612-6502ec9a3c48`
Grouped report: `Docs/researches/groups/group-006612-6502ec9a3c48_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86InstPrinterCommon.cpp`
Purpose: shared assembly-printing utilities for both AT&T and Intel printers.

Important symbols/configuration:
- `printCondCode`, `printSSEAVXCC`, `printVPCOMMnemonic`, `printVPCMPMnemonic`, `printCMPMnemonic` translate immediate predicates into mnemonic suffixes.
- `printCondFlags` formats deferred flag vectors as `{dfv=...}`.
- `printRoundingControl` renders EVEX rounding modifiers.
- `printPCRelImm` handles symbolic vs numeric PC-relative printing.
- `printInstFlags` emits pseudo-prefix annotations like `lock`, `notrack`, `{vex}`, `{evex}`, `{disp8}`, address-size overrides.
- `printVKPair` maps paired mask registers (`K0_K1` etc.) to a printable representative.

Dependencies:
- `X86BaseInfo.h` for opcode classification and TSFlags.
- `MCAsmInfo`, `MCInst`, `MCInstrDesc`, `MCSubtargetInfo`, `Markup`.

Integration role:
- Centralizes suffix/prefix formatting so dialect-specific printers only handle operand syntax and memory formatting.

Risks:
- Many `llvm_unreachable` paths rely on prevalidated immediates/opcodes.
- `printInstFlags` mixes actual prefixes and pseudo-rendering conventions; consumers must understand these are listing annotations, not always explicit source syntax.

Study notes:
- This file is the best place to learn LLVM’s X86 mnemonic-suffix policy for compare families.
- `printPCRelImm` behavior changes under `SymbolizeOperands` and `PrintBranchImmAsAddress`.
