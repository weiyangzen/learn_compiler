# Research: sources/llvm-project/llvm/test/MC/X86/apx/cet-att.s

Source group: `group-006961-f27b7a201686`
Grouped report: `Docs/researches/groups/group-006961-f27b7a201686_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/cet-att.s`
- Purpose: AT&T encoding coverage for APX-enabled CET write-shadow-stack instructions.
- Important details: tests `wrssd`, `wrssq`, `wrussd`, `wrussq` with one `{evex}` baseline case and one extended-register APX case each; memory addressing uses both standard and `%r28/%r29` extended bases, with `ERROR-COUNT-8` for i386 rejection.
- Integration/risk/study notes: these are security-related memory-write instructions, so this file mainly guards parser/encoder support for APX register-file expansion on CET opcodes.
