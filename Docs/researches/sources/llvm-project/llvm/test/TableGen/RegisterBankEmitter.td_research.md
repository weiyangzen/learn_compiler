# Research: sources/llvm-project/llvm/test/TableGen/RegisterBankEmitter.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/RegisterBankEmitter.td`
Purpose: smoke test for register-bank coverage data generation. Important symbols are `ClassA`, `ClassB`, and `GPRRegBank`; dependency is register-bank emitter. Integration role: checks a bank seeded from `ClassA` still records coverage involving subclass-like `ClassB`. Risk/study note: tiny test but relevant for inferred bank coverage.
