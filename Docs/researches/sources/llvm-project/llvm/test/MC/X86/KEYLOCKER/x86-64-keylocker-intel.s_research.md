# Research: sources/llvm-project/llvm/test/MC/X86/KEYLOCKER/x86-64-keylocker-intel.s

Source group: `group-006955-afc0286c05bc`
Grouped report: `Docs/researches/groups/group-006955-afc0286c05bc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/KEYLOCKER/x86-64-keylocker-intel.s`
- Purpose: Intel-syntax mirror of the 64-bit Key Locker tests.
- Important configuration: `-x86-asm-syntax=intel -output-asm-variant=1` with x86-64 triple.
- Important symbols/patterns: mirrors the AT&T file exactly, including `[rip]`, high registers, and wide/non-wide forms.
- Dependencies: Intel parser/printer plus 64-bit encoder.
- Integration role: confirms syntax-mode independence for 64-bit Key Locker support.
- Risks: Intel syntax around RIP-relative memory operands and scaled-index addressing is a common parser edge case.
- Study notes: useful paired reading with the AT&T variant to separate syntax concerns from opcode concerns.
