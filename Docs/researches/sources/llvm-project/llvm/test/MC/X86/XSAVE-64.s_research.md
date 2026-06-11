# Research: sources/llvm-project/llvm/test/MC/X86/XSAVE-64.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/XSAVE-64.s`
- Purpose: 64-bit encoding coverage for `xsave`/`xrstor` plus `xsave64`/`xrstor64` aliases.
- Important symbols/configuration: REX.W-prefixed `xsave64`/`xrstor64`, plain forms without REX.W, and memory forms using `%rdx`, `%rax`, SIB addressing, and absolute disp32.
- Integration role: checks alias spelling and width-sensitive encoding in the 64-bit assembler.
- Risks/study notes: focused on byte identity only; it does not test any architectural XSAVE-state semantics.
