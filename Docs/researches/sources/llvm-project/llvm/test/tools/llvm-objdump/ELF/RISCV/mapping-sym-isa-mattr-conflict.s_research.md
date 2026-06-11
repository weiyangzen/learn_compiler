# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/mapping-sym-isa-mattr-conflict.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/RISCV/mapping-sym-isa-mattr-conflict.s`
Purpose: opposite case to the previous file: conflicting `--mattr=+zfinx` should be dropped for a region advertising `+f`, so `fadd.s` still prints with FPR names. Important config is `.option arch, +f` and a single `fadd.s`. Integration role is conflict resolution between CLI features and mapping-symbol ISA; risk is silent policy changes.
