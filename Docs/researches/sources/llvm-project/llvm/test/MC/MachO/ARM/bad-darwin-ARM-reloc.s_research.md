# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/bad-darwin-ARM-reloc.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/bad-darwin-ARM-reloc.s`
Purpose: validates diagnostics for subtraction expressions involving undefined symbols on Darwin ARM. The failing expressions `.word a - b` and `.word c - b` ensure both minuend and subtrahend restrictions are enforced. Integration role: prevents silently emitting nonsense relocations for unresolved section differences.
