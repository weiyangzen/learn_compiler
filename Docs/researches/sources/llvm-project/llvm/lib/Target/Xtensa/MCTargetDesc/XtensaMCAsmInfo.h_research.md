# Research: sources/llvm-project/llvm/lib/Target/Xtensa/MCTargetDesc/XtensaMCAsmInfo.h

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/MCTargetDesc/XtensaMCAsmInfo.h`
Declares Xtensa’s `MCAsmInfoELF` subclass and the target-specific symbol specifier enum. Important items are `XtensaMCAsmInfo`, override `printSpecifierExpr`, and the `Xtensa::Specifier` values `S_None` and `S_TPOFF` with parse/name helper declarations. It depends on MC asm-info and MC expr types, and is consumed by the MC target descriptor and ELF object writer. Study note: the header advertises TLS specifier support (`S_TPOFF`) even though the `.cpp` implementation is still skeletal.
