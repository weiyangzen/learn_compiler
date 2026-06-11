# Research: sources/llvm-project/llvm/test/tools/gold/X86/Inputs/bcsection.s

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/gold/X86/Inputs/bcsection.s`
Minimal ELF assembly with a normal function and an embedded `.llvmbc` section populated by `.incbin "bcsection.bc"`. It is a gold-plugin input for tests involving embedded bitcode extraction; dependency is the external `bcsection.bc` file.
