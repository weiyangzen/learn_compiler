# Research: sources/llvm-project/llvm/test/MC/X86/apx/adc-att.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/adc-att.s`
- Purpose: broad ATT-syntax APX `adc` encoder suite for x86_64.
- Important symbols/configuration: `{evex}` forced EVEX forms, new three-operand APX forms, byte/word/dword/qword widths, register and memory destinations, immediates of multiple sizes, and a `not llvm-mc` i386 negative run with a fixed error count.
- Integration role: stresses APX parsing, EVEX encoding, high-register handling, and memory-form lowering in the MC layer.
- Risks/study notes: the fixed `ERROR-COUNT-52` makes the negative test brittle; semantics are not tested, only encoding acceptance/rejection.
