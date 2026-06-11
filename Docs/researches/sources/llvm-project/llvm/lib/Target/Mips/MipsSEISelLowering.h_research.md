# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsSEISelLowering.h

Source group: `group-006539-2835f69e9d05`
Grouped report: `Docs/researches/groups/group-006539-2835f69e9d05_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsSEISelLowering.h`
- Purpose: declaration surface for the SE-specific target lowering class.
- Important symbols/config:
  - `MipsSETargetLowering : public MipsTargetLowering`.
  - Public overrides define the main extension points: `allowsMisalignedMemoryAccesses`, `getPreferredVectorAction`, `LowerOperation`, `PerformDAGCombine`, `EmitInstrWithCustomInserter`, `getRepRegClassFor`.
  - `isShuffleMaskLegal()` is hardcoded `false`, forcing custom handling instead of claiming generic shuffle legality.
  - Private helpers mirror the `.cpp` structure: intrinsic lowering, vector lowering, select/load/store/bitcast lowering, and custom inserters.
- Dependencies visible here:
  - Inherits from `MipsISelLowering.h`; uses LLVM DAG and value-type classes.
- Integration role:
  - Acts as the contract consumed by SelectionDAG/legalization and later custom-inserter hooks.
  - Keeps SE-only lowering separate from the generic MIPS base lowering.
- Risks:
  - The interface is large and feature-dense; changes in one helper often require constructor action-table updates too.
  - Minor comment/name drift is visible: some comments for `emitLD_F16_PSEUDO`/`emitST_F16_PSEUDO` mention the wrong pseudo names, and `emitFPROUND_PSEUDO`’s parameter name is `BBi` in the declaration. Not functional by itself, but easy maintenance friction.
- Study notes:
  - Use this header as a map: public overrides show LLVM entry points, private helpers show the main implementation clusters in the `.cpp`.
