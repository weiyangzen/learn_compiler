# Research: sources/llvm-project/llvm/test/MC/X86/SSSE3-64.s

Source group: `group-006958-e8662e596ce5`
Grouped report: `Docs/researches/groups/group-006958-e8662e596ce5_research.md`

## `sources/llvm-project/llvm/test/MC/X86/SSSE3-64.s`
- Purpose: 64-bit SSSE3 encoding coverage for both MMX and XMM forms.
- Important coverage: same SSSE3 families as the 32-bit file, adapted to 64-bit addressing and registers `%mm4` / `%xmm6`.
- Configuration/details: validates absolute disp32, signed 8-bit displacement, SIB addressing, and MMX vs XMM prefix differences in x86-64 mode.
- Dependencies: depends on X86-64 MC address encoding plus correct operand-class dispatch for MMX/XMM instruction twins.
- Integration role: useful for preventing silent drift in the older MMX path, which may receive less day-to-day exercise than SSE/XMM code.
- Risks/study notes: still encoding-only; no coverage of illegal combinations or feature gating beyond successful encoding.
