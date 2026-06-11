# Research: sources/llvm-project/llvm/test/MC/RISCV/rvi-aliases-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvi-aliases-valid.s`
Large alias/pseudo test for base integer assembly, covering `nop/li/mv/not/neg/*z` aliases, branch pseudoinstructions, jump/jalr forms (`j/jr/ret`), CSR shortcuts, `sfence.vma` aliases, and accepted-but-canonicalized spellings. Integration role is disassembler/assembler user-facing syntax stability for the base ISA.
