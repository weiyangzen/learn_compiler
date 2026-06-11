# Research: sources/llvm-project/llvm/test/MC/ARM/big-endian-arm-fixup.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/big-endian-arm-fixup.s`
- Purpose: object-level verification that ARM-mode big-endian fixups are applied with correct byte order in emitted section contents.
- Important symbols/config: `armeb-eabi`, `-filetype=obj`, `llvm-objdump -s`; sections isolate fixup kinds such as conditional/unconditional `bl`, `blx`, branches, PC-relative load/ADR variants, `movw`/`movt`, and raw `FK_Data_{1,2,4}` deltas.
- Dependencies/integration: tests assembler fixup application and endianness handling after relocation resolution, not just pretty-printed encodings.
- Risks/study notes: section-local labels and fixed addends make expected bytes easy to audit; best study file for mapping symbolic fixup names to concrete big-endian output.
