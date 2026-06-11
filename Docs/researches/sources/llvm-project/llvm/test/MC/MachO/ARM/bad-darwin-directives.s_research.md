# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/bad-darwin-directives.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/bad-darwin-directives.s`
Purpose: ensures ELF/EABI-style ARM directives are rejected under Darwin Mach-O parsing. The file probes `.eabi_attribute`, `.cpu`, `.fpu`, `.arch`, `.fnstart`, `.tlsdescseq`, and `.object_arch`, all expected to diagnose as unknown. Study note: this protects dialect separation between Darwin and non-Darwin ARM assemblers.
