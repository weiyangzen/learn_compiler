# Research: sources/llvm-project/llvm/test/MC/X86/apx/enqcmd-att.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/enqcmd-att.s`
- Purpose: Tests APX-capable `enqcmd` and `enqcmds` encodings in AT&T syntax for 32-bit and 64-bit addressing/register cases, including `%r18+` extended registers.
- Important details: Both instruction variants are checked with and without address-size override (`%eax/%ebx` and `%r28d/%r29d` forms produce `0x67`), and i386 rejection is enforced. Integration role is assembler coverage for system/instruction forms with zmmword memory operands; risk is address-size/register-class handling rather than opcode selection.
