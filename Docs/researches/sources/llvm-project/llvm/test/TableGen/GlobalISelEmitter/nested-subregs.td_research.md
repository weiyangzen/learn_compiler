# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/nested-subregs.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/nested-subregs.td`
Purpose: validates nested subregister pattern lowering in GlobalISel. Important symbols are nested `SubRegIndex`/`RegisterWithSubRegs` definitions (`lo8`, `hi8`, `lo16`, `hi16`, `a0wl`, `a0`) and the `Pat` from `G_ANYEXT` to `IMPLICIT_DEF` + `INSERT_SUBREG` + `EXTRACT_SUBREG`; dependencies are core target records and GlobalISel common test scaffolding. Integration role: checks emitter output for subreg immediates, temp regs, register-class constraints, and copy-based root replacement. Risk/study note: useful for studying how nested physical subreg composition becomes generic MI sequences.
