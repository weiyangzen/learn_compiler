# Research: sources/llvm-project/llvm/test/MC/X86/intel-syntax-encoding.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-encoding.s`
Purpose: broad Intel-syntax encoding spot-check suite. Important symbols/config: imm8-sign-extension on `xor/or/cmp/add/adc/sbb`, HLE `acquire/release lock`, `pushf/popf` width variants, short self-jump, `cmpltps` alias lowering, `ret/retf`, and `.set FOO, 2` used in both immediate and indexed forms. Integration role: cross-checks Intel parser, alias handling, and exact emitted bytes on representative instructions; risk/study note: mixed-content regression basket rather than one narrowly scoped feature test.
