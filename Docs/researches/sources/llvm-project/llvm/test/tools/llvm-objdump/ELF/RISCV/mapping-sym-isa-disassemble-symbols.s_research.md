# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/mapping-sym-isa-disassemble-symbols.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/mapping-sym-isa-disassemble-symbols.s`
Purpose: checks that `--disassemble-symbols` still respects region-local ISA mapping symbols. Two globals, `in_v` and `outside_v`, point to identical/related encodings but only the V-region one should decode as `vadd.vv`. Integration role is disassembly-range filtering plus ISA-region lookup; risk is symbol-selected disassembly bypassing mapping-symbol state.
