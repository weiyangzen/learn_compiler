# Research: sources/llvm-project/llvm/test/MC/VE/VFIA.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/VFIA.s`
Vector floating-insert-add-like op `vfia.{d,s}` taking vector, immediate/register scalar, and mode/immediate fields. Role is pinning operand order and precision-bit selection. Risk is low but the mixed-type operands make the parser surface nontrivial.
