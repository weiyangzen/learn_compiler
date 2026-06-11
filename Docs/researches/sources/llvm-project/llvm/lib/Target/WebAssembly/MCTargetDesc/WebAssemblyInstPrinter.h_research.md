# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyInstPrinter.h

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyInstPrinter.h`
- Purpose: declaration of the Wasm MC instruction printer and its annotation state.
- Important symbols: stacks for control flow and EH, `printOperand`, `printBrList`, `printWebAssemblyP2AlignOperand`, `printWebAssemblyMemOrderOperand`, `printWebAssemblySignatureOperand`, `printCatchList`, `printTypeList`.
- Integration/risk/study notes: the public helper surface matches what TableGen-generated asm writer code calls.
