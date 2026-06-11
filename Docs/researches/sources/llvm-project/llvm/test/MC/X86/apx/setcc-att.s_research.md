# Research: sources/llvm-project/llvm/test/MC/X86/apx/setcc-att.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/setcc-att.s`
- Purpose: AT&T-syntax APX test for EVEX-encoded `setcc` byte-result instructions.
- Important symbols/config: enumerates all 16 condition codes, both register and memory destinations; also runs a negative `i386` parse with `ERROR-COUNT-32`.
- Dependencies/integration: `llvm-mc -show-encoding` plus `FileCheck`; exercises APX availability gating and opcode selection `0x40`..`0x4f`.
- Risks: condition-code aliasing/printing can drift; the last check expects printed `setgb (%rax)` after assembling `setg`, so this file also relies on canonicalized disassembly spelling.
- Study notes: every encoding keeps the same EVEX prefix shape except the low opcode nibble matching the condition.
