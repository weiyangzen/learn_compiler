# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2-copy-64-intel.s

Source group: `group-006969-6075bf2d5a61`
Grouped report: `Docs/researches/groups/group-006969-6075bf2d5a61_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2-copy-64-intel.s`
- Purpose: Intel-syntax counterpart for 64-bit `vmovd`/`vmovw` encoding tests.
- Important configuration: `-triple x86_64 -x86-asm-syntax=intel -output-asm-variant=1 --show-encoding`.
- Important symbols: same load/store forms, using explicit `dword ptr` and `word ptr` memory types.
- Coverage pattern: mirrors the AT&T 64-bit file with high registers, RIP-relative addresses, and displacement edge cases.
- Dependencies/integration role: validates Intel parser output against the same backend move encodings, especially for extended registers and RIP-relative memory syntax.
- Risks/study notes: low conceptual complexity, but these files often catch syntax-specific regressions after backend instruction-table changes.
