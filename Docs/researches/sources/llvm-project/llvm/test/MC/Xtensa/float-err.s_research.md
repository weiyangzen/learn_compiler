# Research: sources/llvm-project/llvm/test/MC/Xtensa/float-err.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/float-err.s`
This is the negative validation suite for the Xtensa FP extension. It checks immediate ranges for conversion/rounding instructions (`ceil.s`, `const.s`, `float.s`, `ufloat.s`, `floor.s`, `round.s`, `trunc.s`, `utrunc.s`) and memory offsets for `lsi/lsip/ssi/ssip`. Integration role: FP operand validation and diagnostics. Risk is concentrated in immediate-domain enforcement, especially since several mnemonics share the same `[0,15]` mode field rule.
