# Research: sources/llvm-project/llvm/test/TableGen/ArtificialSubregs.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/ArtificialSubregs.td`
Purpose: register-info regression for artificial subregisters combined with `CoveredBySubRegs`, especially when those registers participate in `RegisterTuples`. Key defs are `ssub`/`dsub`/`qsub` plus artificial `*_hi` indices and tuple classes (`STuples*`, `DTuples*`); it depends on `llvm/Target/Target.td` and `-gen-register-info -register-info-debug`. Integration role: guards TableGen’s inferred lane masks, composed indices, tuple subregs, and class coverage. Risk/study note: this is sensitive to inferred lane-mask numbering and to propagation of artificial-ness through composed tuple subregs.
