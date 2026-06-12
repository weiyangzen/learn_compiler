# Research: sources/rust/compiler/rustc_codegen_cranelift/src/driver/aot.rs

## Purpose

This file implements ahead-of-time code generation for the Cranelift backend. It creates Cranelift object modules for codegen units, emits object files, compiles collected assembly into companion objects, manages incremental work product reuse, emits allocator shims, and produces final output artifacts.

## Important APIs/Data Structures

- `OngoingCodegen`: owns pending module codegen jobs, an optional allocator module, and a `ConcurrencyLimiter`.
- `OngoingCodegen::join`: joins worker threads, records or reuses incremental work products, finalizes compiled modules, and calls `produce_final_output_artifacts`.
- `ModuleCodegenResult`: bundles the regular object, optional global-asm object, and optional reused work product.
- `OngoingModuleCodegen::{Sync, Async}` represents reused synchronous results or spawned compilation threads.
- `make_module`: builds an `UnwindModule<ObjectModule>` with target ISA and function-section policy.
- `emit_cgu` and `emit_module`: finish Cranelift modules, add debug info and ELF producer comments, and write object files.
- `reuse_workproduct_for_cgu`: copies or links cached object files from the incremental cache.
- `codegen_cgu_content`, `module_codegen`, `emit_allocator_module`, and `run_aot` form the main AOT pipeline.

## Control Flow

`run_aot` collects codegen units, ensures dep-graph nodes when incremental compilation is enabled, computes CGU reuse, validates module source expectations, builds `GlobalAsmConfig`, partitions CGUs into todo and reusable sets, and launches codegen with `par_map`. Fresh CGUs enter `module_codegen`, which creates an object module, lowers mono items, and spawns a thread to compile functions, compile accumulated assembly, and emit the object file. Reused CGUs call `reuse_workproduct_for_cgu` synchronously.

`codegen_cgu_content` predefines mono items, then handles each mono item: functions go through `codegen_fn`, naked functions are emitted as naked assembly into `GlobalAsmContext`, statics use `codegen_static`, and `GlobalAsm` items append global assembly. It also creates a possible entry wrapper.

`OngoingCodegen::join` consumes the job list, propagates panics or fatal errors, updates incremental cache entries unless disabled by `CG_CLIF_DISABLE_INCR_CACHE=1`, appends regular and assembly modules, signals the concurrency limiter, aborts on diagnostics, and asks rustc_codegen_ssa to produce final artifacts.

## Dependencies

The module depends on `cranelift_object`, rustc_codegen_ssa output and incremental APIs, rustc mono item metadata, the local `base`, `constant`, `allocator`, `global_asm`, `debuginfo`, `main_shim`, `unwind_module`, `pretty_clif`, and `concurrency_limiter` modules, plus rustc profiling and dep-graph facilities.

## Integration Points

This is the AOT entry point selected by the backend for normal compilation. It integrates with rustc's codegen-unit partitioning, incremental compilation work products, output filename management, self-profiler artifact size reporting, debug info emission, global assembly compilation, allocator shim generation, and final artifact production.

## Risks

- Threaded compilation requires correct ownership of module, debug context, global assembly text, and limiter token lifetime.
- Incremental cache reuse must copy both regular and `.asm` objects when present; missing saved files panic through `expect`.
- `disable_incr_cache` is environment-driven and bypasses cache writes and reuse partitioning.
- Global assembly is emitted as a separate object, so object naming and work-product bookkeeping must stay aligned.
- Naked functions are diverted into global assembly with adjusted linkage and visibility; incorrect handling could make symbols unavailable.

## Test/Build Signals

Signals include successful object emission for normal CGUs, builds with global assembly and naked functions, incremental rebuilds showing `PreLto` or `PostLto` reuse, builds with `CG_CLIF_DISABLE_INCR_CACHE=1`, allocator-using crates, and profiler artifact size recording. Failures commonly show as fatal diagnostics from object creation/writing, cache copy errors, assembler failures, or final artifact production errors.
