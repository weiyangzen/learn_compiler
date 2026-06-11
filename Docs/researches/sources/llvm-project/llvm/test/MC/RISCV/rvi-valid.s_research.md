# Research: sources/llvm-project/llvm/test/MC/RISCV/rvi-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvi-valid.s`
Core integer ISA encoder/disassembler baseline spanning immediates, relocations (`%hi/%lo/%pcrel_hi/%pcrel_lo`), branches, jumps, loads/stores, ALU ops, fences, system calls, and CSR access. It is foundational integration coverage for the MC layer, with notable study value around relocation-bearing operands and symbolic CSR-number handling.
