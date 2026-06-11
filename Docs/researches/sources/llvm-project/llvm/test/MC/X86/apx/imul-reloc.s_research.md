# Research: sources/llvm-project/llvm/test/MC/X86/apx/imul-reloc.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/imul-reloc.s`
- Purpose: Object-file relocation test for APX `imul` immediates, verifying that symbolic immediates on EVEX and `{nf}` forms produce the expected relocation kind by width.
- Important details: `llvm-mc -filetype=obj | llvm-readobj -r` is used instead of `--show-encoding`; expected relocations are `R_X86_64_16`, `R_X86_64_32`, and `R_X86_64_32S` for `imulw/imull/imulq`. Integration role is ABI/tooling coverage for assembler->object emission; main risk is wrong signedness or width selection on relocations, which would not be caught by plain encoding tests.
