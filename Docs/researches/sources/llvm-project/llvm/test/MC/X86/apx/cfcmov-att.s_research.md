# Research: sources/llvm-project/llvm/test/MC/X86/apx/cfcmov-att.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/cfcmov-att.s`
- Purpose: MC encoding/pretty-print test for APX `cfcmov*` conditional fused-CMOV forms in AT&T syntax. It covers many condition codes (`b/be/l/le/ae/a/ge/no/np/ns/ne/p/s/e`), 16/32/64-bit widths, 2-operand and 3-operand forms, register and memory operands, and APX extended registers `%r16`-`%r31`.
- Important details: `llvm-mc -triple x86_64 --show-encoding` output is checked with `FileCheck`; opcode byte changes track condition selection while EVEX fields track width/register class/addressing. Integration-wise this is assembler coverage for APX condition-code instruction tables; main risk is matrix-style omissions or operand-order regressions because the file is largely hand-enumerated.
