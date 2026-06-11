# Research: sources/llvm-project/llvm/test/MC/ARM/big-endian-thumb-fixup.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/big-endian-thumb-fixup.s`
- Purpose: equivalent big-endian object-content checks for Thumb/Thumb1 fixups.
- Important symbols/config: `armeb-eabi`, `.code 16`, `.thumb_func`; covers `fixup_arm_thumb_bl`, `blx`, short branch, conditional branch, `cbz`, literal `ldr`, and Thumb `adr`.
- Dependencies/integration: validates correct halfword ordering and fixup calculation for Thumb encodings in BE object emission.
- Risks/study notes: concise mapping between fixup kind and final bytes; useful baseline before debugging wider Thumb2 BE cases.
