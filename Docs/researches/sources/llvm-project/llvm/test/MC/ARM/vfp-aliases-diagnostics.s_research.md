# Research: sources/llvm-project/llvm/test/MC/ARM/vfp-aliases-diagnostics.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/vfp-aliases-diagnostics.s`
Purpose: negative tests for VFP load/store alias mnemonics when given `{s0}` instead of required `d` register lists. Important aliases are `fstmeax`, `fldmfdx`, `fstmfdx`, `fldmeax`, and predicated `fstmiax*`. Integration role is operand-class diagnostics for alias spellings.
