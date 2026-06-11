# Research: sources/llvm-project/llvm/test/MC/X86/movrs-att-64.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/movrs-att-64.s`
Purpose: covers scalar `movrs` in AT&T syntax across byte/word/dword/qword widths, classic REX and EVEX encodings, extended registers (`r16+`), RIP-relative addressing, and edge displacements. Important symbols are explicit `{evex}` forms and repeated displacement patterns `127/-128`, `268435456`, `291`, `-32(,%rbp,2)`. Integration role: validates mnemonic overloading to size-specific opcodes plus EVEX register-bank expansion; risk is wrong width selection or printer spelling (`movrsb/w/l/q`).
