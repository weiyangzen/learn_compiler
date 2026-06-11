# Research: sources/llvm-project/llvm/test/MC/MachO/lto-set-conditional.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/lto-set-conditional.s`
Purpose: tests `.lto_set_conditional`, which creates no-dead-strip aliases only if the referenced symbol ultimately becomes non-dead-strippable. Symbols `b`, `c`, `d`, `f`, `g` inherit from `a`, while `e` does not appear and `h` follows non-protected `m`; the `ERR` path checks identifier-only parsing. Integration role: linker/LTO metadata emission with deferred symbol resolution.
