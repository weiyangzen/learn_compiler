# Research: sources/llvm-project/llvm/test/MC/X86/amx-avx512-intel.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/amx-avx512-intel.s`
- Purpose: Intel-syntax mirror of the AMX/AVX512 tile-row encoding tests.
- Important symbols/configuration: same instruction family as the ATT file, using `-x86-asm-syntax=intel -output-asm-variant=1`.
- Integration role: ensures both syntax front ends reach the same EVEX encodings.
- Risks/study notes: good parity check, but coverage gaps match the ATT version.
