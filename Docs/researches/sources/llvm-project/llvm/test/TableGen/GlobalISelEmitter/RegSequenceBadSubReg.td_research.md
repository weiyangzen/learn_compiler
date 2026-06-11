# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/RegSequenceBadSubReg.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/RegSequenceBadSubReg.td`
Purpose: skipped-pattern regression for `REG_SEQUENCE` when the requested subreg index is incompatible with the inferred super-register class. Integration role is importer safety: the pattern must be rejected with a warning instead of crashing on absent subclass information.
