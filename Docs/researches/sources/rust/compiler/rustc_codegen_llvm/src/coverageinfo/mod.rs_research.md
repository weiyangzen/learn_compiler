# Research: sources/rust/compiler/rustc_codegen_llvm/src/coverageinfo/mod.rs

## Purpose

This module owns LLVM-specific coverage instrumentation state for a codegen unit and implements the `CoverageInfoBuilderMethods` hook used while translating MIR coverage statements into LLVM profiling intrinsics.

## Important APIs/Data Structures

`CguCoverageContext` stores coverage state per CGU. Its `pgo_func_name_var_map` maps `Instance` values to LLVM globals containing function names required by `instrprof.increment`, and its `covfun_section_name` lazily caches the object-section name for coverage mapping records.

`CodegenCx::coverageinfo_finalize` delegates final map generation to `mapgen::finalize`. `CodegenCx::covfun_section_name` resolves platform-specific section names. `CodegenCx::ensure_pgo_func_name_var` creates or reuses the per-function name global and, by inserting into the map, marks the instance as used for later covfun record emission.

`Builder::add_coverage` is the main builder hook.

## Control Flow

During MIR codegen, `add_coverage` receives an instance and `CoverageKind`. It first checks whether the current crate/CGU has coverage context; mixed coverage builds can carry inlined coverage statements into non-instrumented crates, and those statements are ignored. It then requires both function coverage info and coverage ID info for the instance.

Marker-only coverage statements are expected to have been removed before this stage and are treated as unreachable. For a `VirtualCounter`, the builder looks up the physical counter ID for the basic-coverage-block node. If present, it obtains the PGO function name variable, constructs constants for the function hash, number of counters, and counter index, and emits `instrprof_increment`. If no physical counter exists for the BCB, codegen emits nothing.

## Dependencies

This file depends on `rustc_codegen_ssa` coverage traits, MIR coverage IDs, `FxIndexMap`, `OnceCell`, tracing instrumentation, local `llvm_cov` helpers, local map generation, and LLVM builder methods exposed through `Builder` and `CodegenCx`.

## Integration Points

The module is the bridge between MIR coverage statements and LLVM's instrumentation/profile data model. The name-var map also feeds coverage map finalization because only instances with resolvable function-name globals can safely have covfun records emitted.

## Risks

Mixed-coverage builds currently undercount inlined coverage statements that land in crates without coverage instrumentation. Coverage records and name globals must stay consistent; otherwise `llvm-cov` can fail while resolving function-name hashes.

## Test/Build Signals

Relevant signals are successful `-Cinstrument-coverage` builds, presence of `instrprof.increment` calls in LLVM IR for physical counters, platform-correct covfun sections, and successful `llvm-cov` report generation without unresolved-name failures.
