# Research: sources/llvm-project/llvm/test/MC/X86/dwarf-segment-register.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/dwarf-segment-register.s`
Purpose: verify DWARF register-number mapping for x86 segment registers differs between x86-64 and i386. Important symbols/config: `.cfi_offset` for `%cs/%ds/%ss/%es/%fs/%gs` and expected `reg50`-`reg55` vs `reg40`-`reg45` output. Integration role: tests CFI register mapping in assembler and frame dumper; risk/study note: no machine instructions are needed because the issue is pure metadata numbering.
