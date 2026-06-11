# Research: sources/llvm-project/llvm/test/MC/Mips/directive-ent.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/directive-ent.s`
Purpose: tests `.ent/.end` effects on symbol typing and size, excluding `.pdr` details handled elsewhere. Important symbols/configuration: function `a` has size `0` without `.end`, function `b` gains size `8`, and both become local `Function` symbols in `.text`; the file notes microMIPS currently still uses a 4-byte `nop`. Integration role: symbol metadata coverage for procedure delimiters; risk is failing to mark functions or compute size boundaries.
