# Research: sources/llvm-project/llvm/test/MC/X86/apx/or-reloc.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/or-reloc.s`
Object-file relocation test for APX `or` immediates, using `llvm-readobj -r` to assert relocation width selection (`R_X86_64_8`, `16`, `32`, `32S`) across `{evex}`, `{nf}`, and APX 3-operand/memory variants. This is the only file here that directly checks assembler-to-object integration rather than raw bytes; risk is that it only checks relocation kinds, not encoded offsets or addends.
