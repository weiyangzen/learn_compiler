# Research: sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchInstPrinter.h

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchInstPrinter.h`
- Purpose: declares the LoongArch MC instruction printer API.
- Important symbols: `printInst`, `printRegName`, `printAtomicMemOp`, auto-generated mnemonic/alias hooks, static register-name accessors.
- Dependencies: generated target desc and `MCInstPrinter`.
- Integration role: interface consumed by target registration and asm/disassembly output.
- Risks: `printOperand` is private and intentionally narrow; custom alias operand printing depends on TableGen-generated methods staying consistent.
