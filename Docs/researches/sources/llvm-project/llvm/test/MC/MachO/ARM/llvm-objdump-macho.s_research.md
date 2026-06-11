# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/llvm-objdump-macho.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/llvm-objdump-macho.s`
Purpose: verifies `llvm-objdump` fully disassembles multiple Thumb functions, not just the first symbolized range. `_fib` and `_main` plus a trailing `nop` check symbol boundary handling and sequential decode. Risk: stale symbol/range logic in Mach-O disassembly.
