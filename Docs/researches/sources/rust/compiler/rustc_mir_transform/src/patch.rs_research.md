# Research: sources/rust/compiler/rustc_mir_transform/src/patch.rs

## Purpose
`patch.rs` provides `MirPatch`, a batching utility for MIR transforms that need to add locals, add blocks, insert statements, replace terminators, and nop existing statements while iterating over a body.

## Important APIs/Data Structures
`MirPatch<'tcx>` stores `term_patch_map`, `nop_statements`, `new_blocks`, `new_statements`, `new_locals`, cached cleanup/helper blocks, `body_span`, `next_local`, and `next_block`. Public methods allocate locals/temps, allocate blocks, patch terminators, insert statements, create cached `resume`, `unreachable`, and `terminate` blocks, and finally `apply`.

## Control Flow
`new` snapshots initial local/block counts and discovers reusable empty unwind/resume/unreachable/terminate blocks. Passes enqueue changes. `apply` extends blocks and locals, nops marked statements, stable-sorts inserted statements by location, inserts them with source info copied from neighboring statements or terminators, and applies terminator replacements.

## Dependencies
The utility depends on MIR body data, `FxHashMap`, `Ty`, `Span`, `Idx`, and `tracing` debug instrumentation.

## Integration Points
It is used by transforms such as SROA, simplify branches, shim drop elaboration, async drop shims, and landing-pad cleanup. It allows mutation after visiting without invalidating in-flight MIR traversal state.

## Risks
`MirPatch` only nops statements from the original body; callers cannot use it to remove newly inserted statements. Location sorting must remain stable to preserve insertion order. Terminator patching asserts a single replacement per block. New block/local indexes rely on the body not being independently extended before `apply`.

## Test/Build Signals
Important signals are MIR validation after patch-using passes, CFG cache invalidation by callers when needed, and targeted tests for insertion ordering, source-info preservation, and generated cleanup blocks.
