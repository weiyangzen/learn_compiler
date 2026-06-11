# Research: sources/llvm-project/llvm/test/MC/X86/apx/crc32-att.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/crc32-att.s`
- Purpose: Tests EVEX/APX `crc32` encodings in AT&T syntax for byte/word/dword/qword sources, both register and memory, including extended APX registers.
- Important details: It explicitly requires x86_64 and rejects i386, and distinguishes legacy `{evex}` spellings from APX `%r16+` encodings. Integration role is assembler support for APX register extensions on an existing instruction; risk is width confusion because `crc32b` writes either 32-bit or 64-bit destinations depending on operand form.
