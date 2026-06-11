# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/undef-tied-input.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/undef-tied-input.td`
Purpose: covers defaulted/tied operands whose default is `undef_tied_input`. Important symbols are `undef_tied_1`, `undef_tied_2`, `I1`, `I2`, and the tie constraint `$opt.inactive = $rd`; dependencies are GlobalISel test common files. Integration role: verifies the supported form becomes an `IMPLICIT_DEF` temp feeding the tied optional input, while a typed variant is rejected as “unsupported type.” Risk/study note: highlights how tied inactive operands are synthesized rather than omitted.
