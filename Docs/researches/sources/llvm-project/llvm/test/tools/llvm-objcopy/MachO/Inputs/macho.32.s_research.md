# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/macho.32.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/macho.32.s`
- Purpose: Real 32-bit Mach-O assembly fixture containing `_main`, helper `__Z1fi`, data symbol `_x`, and CFI directives. It exercises text/data section layout, relocations via PIC-style `calll L0$pb` and `_x-L0$pb(%eax)`, and unwind metadata emission.
- Dependencies/integration/risk/study notes: Important symbols are `__Z1fi`, `_main`, `_x`, local label `L0$pb`, and `.subsections_via_symbols`. The study value is that it produces a richer object than YAML, including relocation and CFI side effects that objcopy must preserve.
