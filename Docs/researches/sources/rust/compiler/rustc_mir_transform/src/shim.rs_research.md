# Research: sources/rust/compiler/rustc_mir_transform/src/shim.rs

## Purpose
`shim.rs` generates MIR bodies for compiler-created shim instances such as vtable shims, fn-pointer shims, reify shims, closure `FnOnce` shims, drop glue, thread-local shims, clone shims, ADT constructors, function-pointer address shims, and coroutine-closure construction shims.

## Important APIs/Data Structures
Entry points are `provide`, `make_shim`, and `build_adt_ctor`. Local machinery includes `DerefSource`, `Adjustment`, `CallKind`, `local_decls_for_sig`, `new_body`, `DropShimElaborator`, `CloneShimBuilder`, `FixProxyFutureDropVisitor`, and specialized builders such as `build_call_shim`, `build_drop_shim`, `build_clone_shim`, and `build_construct_coroutine_by_move_shim`.

## Control Flow
`provide` registers `make_shim` as the `mir_shims` provider. `make_shim` dispatches on `ty::InstanceKind`, builds the appropriate MIR body, runs selected MIR cleanup/optimization passes, and returns the result. Drop shims either delegate array drops to slice drops or use `elaborate_drop` with `DropShimElaborator`. Clone shims copy function pointers or clone aggregate fields with cleanup blocks. Call shims adjust receivers, untuple RustCall arguments, make a call, and optionally drop by-value receivers. Constructor and address shims synthesize compact single-block bodies.

## Dependencies
This file depends on rustc type/context APIs, MIR construction APIs, language items, drop elaboration, `MirPatch`, pass manager helpers, deref separation, inlining, simplification, unwind-call aborting, call-guard insertion, and the nested `async_destructor_ctor` module.

## Integration Points
Shim MIR is consumed through the query provider and then optimized through pass-manager pipelines. The generated bodies are tied to `InstanceKind` lowering and codegen ABI expectations.

## Risks
Shim signatures and local declarations must match ABI expectations. Drop glue must preserve cleanup/unwind behavior. Some shims skip validation because generated MIR can require post-analysis param-envs; this makes pipeline correctness and targeted tests important.

## Test/Build Signals
Signals include MIR/codegen tests for calls through vtables/fn pointers, drop glue for arrays and aggregates, clone cleanup behavior, ADT constructor MIR, async drop shims, and successful bootstrap validation of generated shims.
