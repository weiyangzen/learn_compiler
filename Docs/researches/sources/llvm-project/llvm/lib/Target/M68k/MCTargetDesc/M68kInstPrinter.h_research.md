# Research: sources/llvm-project/llvm/lib/Target/M68k/MCTargetDesc/M68kInstPrinter.h

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/MCTargetDesc/M68kInstPrinter.h`
Declares the inst printer and specializes the shared memory-operand printer for each addressing form/size. The large set of `printARI*`/`printPC*` wrappers is mostly dispatch glue connecting generated operand print methods to shared formatting helpers. Study note: operand naming and ordering from TableGen must match these wrappers exactly, or asm printing breaks silently.
