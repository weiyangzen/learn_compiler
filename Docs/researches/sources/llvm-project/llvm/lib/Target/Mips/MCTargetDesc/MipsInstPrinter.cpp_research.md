# Research: sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsInstPrinter.cpp

Source group: `group-006529-d6b735219a11`
Grouped report: `Docs/researches/groups/group-006529-d6b735219a11_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsInstPrinter.cpp`
- Implements assembly printing from `MCInst` to textual MIPS syntax, including aliases and a few mode-dependent directives.
- `printInst()` wraps certain opcodes with `.set push/.set mips32r2/.set pop` for `RDHWR*`, and prints custom `save`/`restore` spellings for compressed forms before falling back to generated writer output and manual aliases.
- Alias logic covers common canonicalizations such as `beq $zero,$zero` -> `b`, `beqz`/`bnez`, `bal`, `jr`, `jalr`, `not`, and `move`.
- Operand printers handle branch target address formatting, jump immediates, memory syntax, FCC condition-code strings, save/restore operands, and register lists.
- Integration role: human-readable assembler/disassembler output sits on top of generated `MipsGenAsmWriter.inc` plus these handwritten special cases.
- Risks: aliases are semantics-preserving only under precise register patterns; changing operand order/decoding elsewhere can alter printed syntax unexpectedly. `printSHFMask()` is still unimplemented.
- Study note: this file pairs naturally with `MipsDisassembler.cpp`; together they define the decode-print user experience.
