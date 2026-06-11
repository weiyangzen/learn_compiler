# Research: sources/llvm-project/llvm/lib/Target/MSP430/MSP430RegisterInfo.td

Source group: `group-006528-0de8d2524187`
Grouped report: `Docs/researches/groups/group-006528-0de8d2524187_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430RegisterInfo.td`
Declarative register model: byte/word register pairs, subregister index, alt names (`pc`, `sp`, `sr`, `cg`, `fp`), DWARF numbers, and the `GR8`/`GR16` register classes. Integration role is broad across RA, asm parsing/printing, debug info, and TableGen-generated enums; study note: special registers are present in allocable classes but later reserved imperatively.
