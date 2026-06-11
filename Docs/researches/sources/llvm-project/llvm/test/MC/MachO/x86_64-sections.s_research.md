# Research: sources/llvm-project/llvm/test/MC/MachO/x86_64-sections.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/x86_64-sections.s`
Purpose: x86_64 analogue of the section-mapping catalog, excluding 32-bit-only stub/pointer directives. Important symbols/configuration: 31 expected sections, correct section types for literals, mod init/term, and legacy ObjC buckets, plus `MH_SUBSECTIONS_VIA_SYMBOLS`. Integration role: preserves 64-bit Mach-O directive mapping behavior; risk is accidental divergence from i386 rules or wrong 64-bit load-command sizing.
