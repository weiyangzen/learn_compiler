# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32i-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32i-invalid.s`
Broad negative RV32I semantic/parser regression covering fence arguments, immediate classes, CSR ranges/names, required relocations, invalid mnemonics/registers/operand counts, missing extensions, TP-relative `%tprel_add`, and malformed memory syntax. This is foundational MC validation coverage; study note: it exposes many operand-class names used by the assembler’s diagnostic surface.
