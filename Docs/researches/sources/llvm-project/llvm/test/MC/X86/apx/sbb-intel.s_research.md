# Research: sources/llvm-project/llvm/test/MC/X86/apx/sbb-intel.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/sbb-intel.s`
- Purpose: APX Intel-syntax assembler test for `sbb`, checking printed mnemonic forms and exact EVEX encodings from `llvm-mc`.
- Important symbols/config: uses `{evex}` for 2-operand destructive forms and APX 3-operand non-destructive forms like `sbb cl, bl, 123`; covers `imm8`, `imm16`, `imm32`, reg-reg, reg-mem, mem-reg, and all scalar widths.
- Dependencies/integration: driven by `llvm-mc -x86-asm-syntax=intel -output-asm-variant=1` and validated by `FileCheck`; this is a backend MC encoding/pretty-print regression test.
- Risks: broad operand matrix means assembler bugs can hide in EVEX prefix fields, width selection, high-register encoding, or Intel operand-order printing; no negative cases here.
- Study notes: `0x80/0x81/0x83` cover immediate forms, `0x18/0x19/0x1a/0x1b` cover register/memory forms; the extra destination register in APX 3-operand cases is the main feature under test.
