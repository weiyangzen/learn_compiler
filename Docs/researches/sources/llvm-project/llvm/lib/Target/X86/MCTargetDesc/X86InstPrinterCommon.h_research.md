# Research: sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86InstPrinterCommon.h

Source group: `group-006612-6502ec9a3c48`
Grouped report: `Docs/researches/groups/group-006612-6502ec9a3c48_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86InstPrinterCommon.h`
Purpose: abstract shared base for X86 instruction printers.

Important symbols/configuration:
- Inherits `MCInstPrinter`.
- Requires subclass `printOperand`.
- Exposes common helpers for condition-code suffixes, compare mnemonic printing, rounding control, and PC-relative immediates.
- Protected helpers support shared flag/segment/mask-pair printing.

Dependencies:
- Depends on `llvm/MC/MCInstPrinter.h`.

Integration role:
- Base class for `X86ATTInstPrinter` and `X86IntelInstPrinter`, enforcing a shared feature set while leaving operand dialect differences virtual.

Risks:
- Minimal interface, but callers must know which helpers are safe only after opcode validation.

Study notes:
- The separation between public helper methods and protected structural helpers mirrors “mnemonic logic vs dialect plumbing”.
