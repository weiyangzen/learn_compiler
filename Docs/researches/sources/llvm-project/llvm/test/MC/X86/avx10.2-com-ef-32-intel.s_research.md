# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2-com-ef-32-intel.s

Source group: `group-006969-6075bf2d5a61`
Grouped report: `Docs/researches/groups/group-006969-6075bf2d5a61_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2-com-ef-32-intel.s`
- Purpose: Intel-syntax twin of the previous file for 32-bit mode, ensuring the same `vcomx*`/`vucomx*` encodings are accepted and printed canonically in Intel syntax.
- Important configuration: `-triple i386 -x86-asm-syntax=intel -output-asm-variant=1 --show-encoding`.
- Important symbols: same six compare instructions, with register-register and memory-source forms; `{sae}` appears as a trailing Intel operand modifier.
- Coverage pattern: typed memory operands (`qword ptr`, `word ptr`, `dword ptr`) are explicit, so the file also checks Intel parser size resolution.
- Dependencies/integration role: complements the AT&T test by exercising the other parser frontend while sharing the same backend EVEX encoding tables.
- Risks/study notes: this file is mostly syntax-surface coverage; backend bugs would likely reproduce in both syntax variants, but parser-format regressions may only show up here.
