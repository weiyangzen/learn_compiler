# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kRegisterInfo.td

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kRegisterInfo.td`
TableGen register file definition for integer, FP, pseudo, tail-call, and spill-order classes. Important symbols are subregister indices `MxSubRegIndex8Lo/16Lo`, register multiclasses for `D0-D7`, `A0-A7/SP`, pseudo `CCR/SR/PC`, allocatable classes (`DR*`, `AR*`, `XR*`, `FP*`), tail-call-limited classes (`*_TC`), and spill-order classes `SPILL`/`SPILL_R`. It drives generated encoding values, asm names, register-class legality, and mask-printing order; risk is that many hand-written helpers in C++ depend on these exact class memberships and ordering.
