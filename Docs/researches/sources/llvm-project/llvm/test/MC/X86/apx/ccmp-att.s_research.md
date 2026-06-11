# Research: sources/llvm-project/llvm/test/MC/X86/apx/ccmp-att.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/ccmp-att.s`
- Purpose: exhaustive AT&T positive test for APX `ccmp*` instructions, covering flag-vector syntax, condition-code families, operand widths, operand kinds, aliases, case insensitivity, and `{evex} cmp*` aliasing.
- Important details: `ERROR-COUNT-466` enforces x86_64-only support; first block verifies `dfv` flag-set encoding and normalization, then a huge matrix covers condition codes (`b`, `f`, `l`, `le`, `ae`, `a`, `ge`, `g`, `no`, `ns`, `ne`, `be`, `o`, `s`, `t`, `e`) over imm/reg/mem and width variants; later blocks verify case-insensitive flag names and aliases like `{evex} cmp* -> ccmpt* {dfv=}` and condition-code synonyms (`ccmpc`, `ccmpnae`, etc.).
- Integration/risk/study notes: this is the central APX CCMP semantic/encoding test. It stresses parser normalization, opcode selection, immediate-width optimization, and alias resolution simultaneously; any table-driven refactor around CCMP will likely fail here first.
