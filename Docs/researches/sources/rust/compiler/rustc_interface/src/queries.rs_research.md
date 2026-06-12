# Research: sources/rust/compiler/rustc_interface/src/queries.rs

## Purpose

This file defines `Linker`, the object that owns the state returned from frontend codegen and completes backend joining, incremental work-product serialization, optional rlink emission, and final linking. It separates the `TyCtxt`-bound codegen start from later linking after analysis data can be dropped.

## Important APIs/Data Structures

- `Linker` stores `DepGraph`, output filenames, optional crate hash, `CrateInfo`, encoded metadata, and the opaque ongoing-codegen payload.
- `Linker::codegen_and_build_linker(tcx, codegen_backend) -> Linker` calls `passes::start_codegen`, clones output and dep-graph state, and records crate hash for incremental compilation.
- `Linker::link(self, sess, codegen_backend)` joins codegen, prints backend timing/statistics, saves incremental work products, finalizes the incremental directory, optionally writes `.rlink`, or invokes backend linking.
- `CompiledModules`, `CrateInfo`, and `EncodedMetadata` are the core backend data handed between frontend and linker phases.

## Control Flow

`codegen_and_build_linker` is called while `TyCtxt` is still available. It starts codegen and captures enough data to finish without needing to keep the full compiler context alive. `link` downcasts `ongoing_codegen`; if it is already `CompiledModules`, this was a check/no-codegen style build, otherwise the backend's `join_codegen` completes async/parallel code generation.

After codegen joining, it emits LLVM timing/statistics if requested, ends the codegen timing section, copies metadata into the incremental cache as a work product, aborts on errors, serializes work-product indices, drops the dep graph under profiler accounting, and finalizes the incremental directory. If no executable or metadata output was requested, it returns. If `-Z no-link` is active, it serializes an rlink file. Otherwise it enters the linking timing section and calls `codegen_backend.link`.

## Dependencies

The file depends on codegen traits, incremental compilation, metadata, session timing/diagnostics, dep graph, output configuration, and `IndexMap` work-product storage. It also uses `passes::start_codegen` as its frontend entry point.

## Integration Points

`Linker` is the integration object between `rustc_interface` query execution and codegen backend implementations. It is also where incremental compilation artifacts are persisted and where `-Z no-link`, LLVM statistics, JSON statistics output, and final linker invocation are coordinated.

## Risks

- The opaque `Box<dyn Any>` protocol must match backend expectations; an incorrect downcast path would panic or skip join work.
- Incremental directory finalization must happen after all work-product writes and before no further incremental access occurs.
- Early returns based on output types can silently suppress linking, so output-type semantics must remain aligned with session config.
- Error handling before link is deliberate; moving `abort_if_errors` can cause stale or invalid artifacts.

## Test/Build Signals

Signals include compiler codegen/link tests, incremental tests, `-Z no-link`/rlink tests, and builds that request metadata-only outputs. Useful targeted checks are `x test tests/run-make`, `x test tests/incremental`, and backend-specific compile tests when changing join/link behavior.
