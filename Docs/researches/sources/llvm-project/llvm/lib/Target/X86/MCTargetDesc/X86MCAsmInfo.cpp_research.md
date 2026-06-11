# Research: sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86MCAsmInfo.cpp

Source group: `group-006612-6502ec9a3c48`
Grouped report: `Docs/researches/groups/group-006612-6502ec9a3c48_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/MCTargetDesc/X86MCAsmInfo.cpp`
Purpose: defines target/format-specific assembler metadata for X86 across Darwin, ELF, Microsoft COFF/MASM, and GNU COFF.

Important symbols/configuration:
- CLI flags:
  - `-x86-asm-syntax` selects AT&T vs Intel assembler dialect.
  - `-mark-data-regions` controls jump-table data-region marking.
- `atSpecifiers[]` maps X86 target expression specifiers (`GOTPCREL`, `TLSGD`, `SECREL32`, etc.) to textual suffixes.
- Constructors set pointer size, stack slot size, comment string, exception model, dialect, naming rules, MASM quirks, and Darwin personality-symbol expression behavior.
- `isValidX86UnquotedName` rejects Intel-syntax reserved identifiers.

Dependencies:
- `X86MCAsmInfo.h`, `MCAsmInfo*` base classes, `Triple`, `CommandLine`, `MCSymbolRefExpr`.

Integration role:
- Supplies assembler syntax/ABI metadata to printers, parsers, and object emission.

Risks:
- Dialect-sensitive identifier validation means symbol validity depends on output syntax choice.
- OS/ABI branching is dense; misclassification changes pointer size, exception format, or comment syntax.

Study notes:
- The file is partly policy, partly compatibility workaround; Darwin comments explain historical toolchain constraints.
- `initializeAtSpecifiers` is the binding point between `X86::S_*` enums and textual asm modifiers.
