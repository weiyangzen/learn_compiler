# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcTargetTransformInfo.h

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcTargetTransformInfo.h`
Purpose: declares the SPARC TTI implementation.

Important symbols/configuration: stores `ST` and `TLI`, defines register-class enum `GPRRC/FPRRC/FP128RRC/VRRC`, and overrides popcount/register queries. `getPartialReductionCost` always returns invalid cost.

Dependencies/integration: instantiated by `SparcTargetMachine::getTargetTransformInfo`.

Risks: explicit invalid partial-reduction cost means the generic optimizer should not assume a supported cost model there; vector reductions remain effectively unmodeled.

Study notes: header makes the intended scope clear: a narrow TTI shim, not a full custom cost model.
