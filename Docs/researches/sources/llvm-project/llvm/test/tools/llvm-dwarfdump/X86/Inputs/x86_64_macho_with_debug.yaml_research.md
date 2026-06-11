# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/Inputs/x86_64_macho_with_debug.yaml

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/Inputs/x86_64_macho_with_debug.yaml`
64-bit Mach-O YAML analogue of the i386 fixture, with `__text`, `__debug_info`, and a single `_main` symbol. It exists to exercise Mach-O container parsing and basic debug-section recognition on x86_64. No meaningful DWARF semantics are visible from the prompt beyond section presence and layout. Risk is low and mostly tied to Mach-O load-command/schema drift.
