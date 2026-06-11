# Research: sources/llvm-project/llvm/test/TableGen/AsmPredicateCombiningRISCV.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/AsmPredicateCombiningRISCV.td`
Purpose: the RISC-V compressor analogue of the previous test, validating combined `AssemblerPredicate` handling in `CompressPat` emission. Important symbols are `BigInst`, `SmallInst1..5`, and `CompressPat` rules guarded by `AsmPred1..3`. Role: guards compressor-side feature checks in `compressInst`, `uncompressInst`, and `isCompressibleInst`. Risk/study note: this catches divergence between assembler predicate lowering and RISC-V-specific compression predicates.
