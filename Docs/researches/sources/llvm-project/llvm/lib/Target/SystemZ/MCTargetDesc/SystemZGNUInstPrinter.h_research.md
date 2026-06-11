# Research: sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZGNUInstPrinter.h

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZGNUInstPrinter.h`
Purpose: declares the GNU-syntax SystemZ MC instruction printer.

Important symbols/configuration: derives from `SystemZInstPrinterCommon`, exposes generated `getMnemonic`, `printInstruction`, `getRegisterName`, and overrides `printInst`. `printFormattedRegName` is private and customizes `%reg` rendering.

Dependencies/integration: used by MC layer consumers needing GNU syntax output.

Risks: header is straightforward; actual formatting logic is mostly generated or inherited.

Study notes: useful mainly to see the split between common printer logic and GNU-specific presentation.
