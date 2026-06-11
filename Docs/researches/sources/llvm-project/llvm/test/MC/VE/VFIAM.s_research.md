# Research: sources/llvm-project/llvm/test/MC/VE/VFIAM.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/VFIAM.s`
Four-operand vector FP op `vfiam.{d,s}` with two vector sources plus immediate/register control. Dependencies are higher-arity vector parser paths; role is ensuring correct field ordering when both `%vix` and `%s` immediates appear. Study note: this and neighboring files exercise the uncommon 4-operand vector encoding class.
