# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/Inputs/i386_macho_with_debug.yaml

Source group: `group-006997-75fd351070bb`
Grouped report: `Docs/researches/groups/group-006997-75fd351070bb_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/Inputs/i386_macho_with_debug.yaml`
Minimal 32-bit Mach-O YAML fixture with `__text`, `__debug_info`, one `_main` symbol, and standard load commands. It is an input sample for Mach-O DWARF handling rather than a full semantic test case; the visible data mostly exercises container parsing and symbol-table presence. Integration is with `yaml2obj`/Mach-O readers. Risk is low, though the `__debug_info` payload is opaque here and cannot be interpreted without companion expectations.
