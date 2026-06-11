# Research: sources/llvm-project/llvm/test/MC/X86/avx512vp2intersect-32-intel.s

Source group: `group-006982-e1f71711d91e`
Grouped report: `Docs/researches/groups/group-006982-e1f71711d91e_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512vp2intersect-32-intel.s`
- Purpose: Intel-syntax twin of the 32-bit VP2INTERSECT AT&T test.
- Important configuration: `-x86-asm-syntax=intel -output-asm-variant=1`; checks Intel operand order like `k0, zmm1, zmm2` and typed memory operands (`zmmword ptr`, `qword ptr`).
- Dependencies/integration: relies on Intel-syntax parser, operand pretty-printing, and the same EVEX encoding backend as the AT&T file.
- Integration role: proves both syntax frontends map to identical encodings for the same instruction family.
- Risks/study notes: useful for studying syntax-only differences; encoded bytes are intentionally identical to the AT&T version, so mismatches isolate parser/printing bugs.
