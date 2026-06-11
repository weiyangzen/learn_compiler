# Research: sources/llvm-project/llvm/test/MC/X86/KEYLOCKER/x86-64-keylocker-att.s

Source group: `group-006955-afc0286c05bc`
Grouped report: `Docs/researches/groups/group-006955-afc0286c05bc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/KEYLOCKER/x86-64-keylocker-att.s`
- Purpose: 64-bit AT&T syntax Key Locker encoding coverage.
- Important configuration: `llvm-mc -triple x86_64-unknown-unknown --show-encoding`.
- Important symbols/patterns: same Key Locker family as the 32-bit file, but now stresses REX prefixes, extended registers like `%r8`, `%r14`, `%xmm6`, `%xmm7`, and RIP-relative forms like `(%rip)`.
- Dependencies: 64-bit X86 MC encoding, including RIP-relative addressing and extended-register encoding.
- Integration role: validates that the feature works under x86-64 addressing/register rules, not just in i386 mode.
- Risks: RIP-relative and extended-register combinations are common sources of encoding regressions; wide forms without explicit XMM destinations remain easy to mis-handle.
- Study notes: this file is particularly useful for seeing how Key Locker opcodes combine with REX and RIP-relative addressing.
