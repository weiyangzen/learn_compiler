# Research: sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86IntelInstPrinter.h

Source group: `group-006612-6502ec9a3c48`
Grouped report: `Docs/researches/groups/group-006612-6502ec9a3c48_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86IntelInstPrinter.h`
Purpose: public declaration of the Intel-syntax printer and its memory-operand convenience wrappers.

Important symbols/configuration:
- Final subclass of `X86InstPrinterCommon`.
- Declares generated hooks: `printAliasInstr`, `printCustomAliasOperand`, `getMnemonic`, `printInstruction`, `getRegisterName`.
- Provides many thin typed-memory wrappers (`printbyte/word/dword/... ptr`, `printSrcIdx*`, `printDstIdx*`, `printMemOffs*`).

Dependencies:
- `X86InstPrinterCommon.h`, `raw_ostream`.

Integration role:
- Header-level interface consumed by MC target registration and by helper code needing stable Intel register names.

Risks:
- Many wrappers are inline and purely syntactic; bugs in base memory printers propagate widely.

Study notes:
- `getRegisterName` is important outside printing too; `populateReservedIdentifiers` uses it to seed Intel keyword collisions.
