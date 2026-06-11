# Research: sources/llvm-project/llvm/test/MC/MachO/symbol-flags.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/symbol-flags.s`
Purpose: comprehensive symbol-attribute matrix for Mach-O directives like `.reference`, `.weak_reference`, `.weak_definition`, `.lazy_reference`, `.private_extern`, `.no_dead_strip`, `.symbol_resolver`, and `.desc`. The checks validate resulting `RefType`, `WeakRef`, `WeakDef`, `PrivateExtern`, `NoDeadStrip`, and raw desc-derived flags across many symbols. Integration role: this is the central symbol-flags behavioral spec for the assembler.
