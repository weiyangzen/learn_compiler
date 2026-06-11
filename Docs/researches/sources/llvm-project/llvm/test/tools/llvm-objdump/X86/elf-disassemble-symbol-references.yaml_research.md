# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/X86/elf-disassemble-symbol-references.yaml

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/X86/elf-disassemble-symbol-references.yaml`
Purpose: tests how disassembly annotates branch/memory references with symbol names in ET_EXEC and ET_REL cases. Important cases are a call to an address with a symbol, a call to an address without a symbol, and a RIP-relative memory operand to `data1`; the relocatable doc shows when section-local symbol matches are chosen and relocation targets are not. Integration role is symbol lookup policy in operand comments; risk is subtle precedence rules.
