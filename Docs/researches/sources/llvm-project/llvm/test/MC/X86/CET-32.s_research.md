# Research: sources/llvm-project/llvm/test/MC/X86/CET-32.s

Source group: `group-006952-a25173277dcf`
Grouped report: `Docs/researches/groups/group-006952-a25173277dcf_research.md`

## `sources/llvm-project/llvm/test/MC/X86/CET-32.s`
- Purpose: 32-bit encoding test for CET/shadow-stack and indirect-branch tracking instructions.
- Important symbols/config: Checks `clrssbsy`, `endbr64`, `endbr32`, `incsspd`, `rdsspd`, `rstorssp`, `saveprevssp`, `setssbsy`, `wrssd`, `wrussd`.
- Dependencies: MC support for CET opcodes, both memory and register forms, FileCheck.
- Integration role: Ensures assembler recognizes CET mnemonics and emits correct encodings for shadow-stack state ops and write-shadow-stack instructions.
- Risks: Not all CET instructions or privilege constraints are covered. `endbr64` appears in a 32-bit test intentionally as an encoding check, but runtime validity is outside scope.
- Study notes: Helpful for distinguishing plain vs user-shadow-stack write forms by opcode prefix (`0x66` on `wrussd`).
