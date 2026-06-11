# Research: sources/llvm-project/llvm/lib/Transforms/IPO/MergeFunctions.cpp

Source group: `group-006650-be9f9b3c31ac`
Grouped report: `Docs/researches/groups/group-006650-be9f9b3c31ac_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/MergeFunctions.cpp`
Purpose: implements the IPO `mergefunc` pass that finds structurally equivalent LLVM IR functions, maintains them in a total order, and folds duplicates by deleting, aliasing, or thunking one function to another. The visible code covers pass entrypoints, eligibility filtering, function ordering, deferred reprocessing, direct-caller rewriting, thunk/alias creation, and the debug-info-preserving thunk path.

Important symbols/configuration:
- `MergeFunctionsPass::run`, `runOnModule`, `runOnFunctions`: public pass entrypoints for full-module and subset execution.
- `FunctionNode`: wraps `Function` plus `StructuralHash(*F)` for ordered-set insertion; `replaceBy` updates the in-tree representative after swaps.
- `MergeFunctions::FnTree` and `FNodesInTree`: core dedup state. `FnTree` uses `FunctionNodeCmp`, which first compares structural hash, then `FunctionComparator`.
- `Deferred`: weak-handle worklist for functions invalidated by RAUW/caller rewrites and re-analyzed in later sweeps.
- CLI/debug knobs:
  - `mergefunc-verify`: debug-only relation sanity check via `doFunctionalCheck`.
  - `mergefunc-preserve-debug-info`: keeps the original function as the thunk shell, preserving parameter-related debug records/instructions.
  - `mergefunc-use-aliases`: enables alias emission when legal.
- Stats: `NumFunctionsMerged`, `NumThunksWritten`, `NumAliasesWritten`, `NumDoubleWeak`.

Dependencies and integration:
- Heavy dependence on LLVM IR utilities: `StructuralHash`, `FunctionComparator`, `IRBuilder`, `GlobalAlias`, `ValueHandle`, debug metadata APIs, and `collectUsedGlobalVariables`.
- Integration with module symbol semantics is explicit:
  - `Used` tracks `llvm.used`/`llvm.compiler.used`, avoiding unsafe whole-function RAUW when symbol identity matters.
  - `copyMetadataIfPresent(..., "type"/"kcfi_type")` preserves CFI/KCFI-relevant metadata on synthesized thunk/internal functions.
  - `canCreateThunkFor` blocks varargs, kernel calling convention, and tiny functions.
- `DelToNewMap` exposes deleted-to-representative mappings for subset runs.

Behavioral notes:
- `run` prefilters by `StructuralHash`, only deferring functions whose hash collides with a neighbor after stable sort. Unique hashes are never compared further.
- `mergeTwoFunctions` has two main paths:
  - Interposable/ODR-sensitive case: creates a new shared implementation, then rewrites both originals as alias/thunk frontends.
  - Non-interposable case: prefers direct caller retargeting or whole-use replacement, and only emits a thunk/alias if needed.
- `isFuncOrderCorrect` defines the canonical survivor among equal functions: ODR before non-ODR, strong before weak/interposable, external before local, then lexical name order for deterministic cross-module behavior.
- `MergeFunctionsPDI` changes semantics materially: direct call sites to `G` are intentionally preserved for debugability, and only parameter-related debug records plus the new forwarding call/return remain in the thunk body.

Risks:
- Correctness depends on `FunctionComparator` inducing a true total order; the debug-only verifier checks symmetry/transitivity but is opt-in.
- `removeUsers` only strips functions containing instruction users before RAUW; non-instruction users are not reconsidered here, so correctness relies on surrounding LLVM invariants.
- Alias creation is intentionally restricted to `hasGlobalUnnamedAddr()` and supported linkage classes; enabling aliases changes symbol-level behavior and may interact with downstream tooling.
- Debug-info preservation path is invasive: it mutates the original CFG in place, deletes non-parameter entry-block state, and assumes the filtered records/instructions are sufficient for acceptable debug fidelity.
- The visible subset ends at `removeUsers`; study of full lifecycle should continue into any remaining helper logic below this excerpt if present.

Study notes:
- Read this file together with `FunctionComparator` and `StructuralHash` to understand the equivalence contract.
- Pay attention to the distinction between IR equivalence, symbol identity, and linkage/interposition legality; most complexity is in preserving those semantics while still folding code.
- The `MergeFunctionsPDI` path is effectively a separate transformation mode layered on top of the normal merge logic.
