# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/KCFI.cpp

Source group: `group-006667-8ca81f05f9f3`
Grouped report: `Docs/researches/groups/group-006667-8ca81f05f9f3_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/KCFI.cpp`

Purpose: function pass `KCFIPass::run` lowers `kcfi` operand bundles on indirect calls into explicit IR checks plus `debugtrap` for targets that do not lower KCFI in the backend.

Important symbols/configuration:
- `DiagnosticInfoKCFI`: custom diagnostic used for incompatible attribute reporting.
- Module gate: pass exits unless module flag `"kcfi"` is present.
- Function attribute check: rejects `"patchable-function-prefix"` with generic lowering because inserted NOP size is unknown.
- `NumKCFIChecks`: counts transformed checks.
- ARM/Thumb special case: clears function-pointer LSB before reading the hash slot.

Dependencies and mechanics:
- Scans `instructions(F)` for `CallInst` carrying operand bundle `LLVMContext::OB_kcfi`.
- Uses `CallBase::removeOperandBundle` to clone the call without the bundle, preserving metadata and replacing uses.
- For indirect calls only, computes `HashPtr = gep i32, FuncPtr, -1`, loads expected type hash from memory immediately before the function entry, compares against the bundle hash, splits the block with `SplitBlockAndInsertIfThen`, and inserts `llvm.debugtrap`.
- Uses `MDBuilder::createUnlikelyBranchWeights()` to bias the failure edge.

Integration role:
- Sits between frontend-emitted KCFI bundles and backend codegen, converting abstract CFI intent into explicit IR control flow and trap behavior when target support is missing.

Risks:
- Assumes KCFI hash lives at `i32[-1]` relative to callable entry; ABI/layout mismatch would miscompile or trap incorrectly.
- Only handles `CallInst` discovered in the function walk; behavior depends on bundle placement already being canonical.
- Diagnostic for `patchable-function-prefix` is emitted, but the pass continues transforming.
- ARM/Thumb pointer normalization is architecture-specific; other pointer tagging schemes are not handled here.

Study notes:
- This is a small, self-contained example of operand-bundle lowering.
- Key pattern to study is “clone call without bundle, then materialize side-checks around the cloned call”.
- The pass preserves nothing on change because it mutates instructions and CFG.
