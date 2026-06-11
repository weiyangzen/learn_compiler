# Research: sources/llvm-project/llvm/test/MC/X86/apx/idiv-att.s

Source group: `group-006962-9a4c16cb3a54`
Grouped report: `Docs/researches/groups/group-006962-9a4c16cb3a54_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/idiv-att.s`
- Purpose: AT&T-syntax coverage for APX EVEX and `{nf}` signed divide (`idiv`) across all operand widths and register/memory divisor forms.
- Important details: The structure mirrors `div-att.s`, with only opcode-extension differences (`/7` group vs `/6` for `div`) and enforced x86_64-only support. Integration role is APX prefix enablement for signed divide; study note is that `idiv` and `div` should be read together because they test the same parser/encoder paths with adjacent ModRM group slots.
