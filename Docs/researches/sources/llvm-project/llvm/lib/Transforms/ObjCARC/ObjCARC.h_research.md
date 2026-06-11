# Research: sources/llvm-project/llvm/lib/Transforms/ObjCARC/ObjCARC.h

Source group: `group-006669-9889db2975eb`
Grouped report: `Docs/researches/groups/group-006669-9889db2975eb_research.md`

## `sources/llvm-project/llvm/lib/Transforms/ObjCARC/ObjCARC.h`
- Purpose: common ARC helper declarations and inline utilities shared across ARC passes.
- Important symbols/config: `EraseInstruction` replaces forwarding/noop-on-null call uses before deleting; `getreturnRVOperand`, `getEquivalentPHIs`, `getRVInstMarker`, `createCallInstWithColors`, and `BundledRetainClaimRVs` are key utilities.
- Dependencies/integration: ties together ARC analysis utils, ObjCARC util helpers, EH personality handling, and local dead-instruction cleanup.
- Risks/study notes: `EraseInstruction` assumes specific ARC call semantics and will assert if used on the wrong instruction kind; bundled RV bookkeeping mixes IR mutation and operand-bundle surgery.
