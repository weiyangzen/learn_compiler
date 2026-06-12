# Research: sources/rust/compiler/rustc_codegen_llvm/src/coverageinfo/mapgen/unused.rs

## Purpose

This file preserves coverage visibility for functions that were instrumented but do not otherwise participate in LLVM codegen. Normal per-CGU coverage map emission only sees functions whose code is generated in that CGU; this module runs in the designated code coverage dead-code CGU and adds coverage function records plus name globals for eligible unused functions.

## Important APIs/Data Structures

`prepare_covfun_records_for_unused_functions` is the public entry point. It appends `CovfunRecord` values to an existing coverage record vector and emits a special `__llvm_coverage_names` global array when unused names exist.

`UnusedInstance` stores a dummy `ty::Instance` and its cached `ty::SymbolName`. `UsageSets` holds `all_mono_items`, `used_via_inlining`, and `missing_own_coverage`, which together decide whether a MIR definition needs a dead-code coverage record.

`make_dummy_instance` constructs a monomorphic-looking placeholder instance by filling lifetimes with erased regions and non-lifetime generics with parameter placeholders.

## Control Flow

The top-level function asserts it is running in the dead-code CGU, gathers unused instances, sorts by symbol name for deterministic output, and tries to build a `CovfunRecord` for each instance via `prepare_covfun_record`. When a record is produced, its symbol name is also placed into a global constant string list. If that list is non-empty, the file emits an internal constant global named `__llvm_coverage_names`, which LLVM instrumentation later folds into coverage name data.

`gather_unused_function_instances` computes usage sets once, iterates over all local MIR keys, filters for definitions eligible for coverage, excludes functions already represented in codegen or inlined coverage, and includes functions whose own coverage counters were eliminated by MIR transforms.

`prepare_usage_sets` walks all monomorphized function items in all CGUs, inspects MIR coverage statements, records coverage seen through inlining, and marks functions with `function_coverage_info` but no surviving own coverage statements.

## Dependencies

The file depends on rustc middle MIR, monomorphization partitions, type context queries, `DefIdSet`, LLVM value construction helpers from `CodegenCx`, and local coverage map generation through `coverageinfo::mapgen::covfun`.

## Integration Points

It is invoked by coverage map finalization for the dead-code CGU. Its emitted `CovfunRecord`s join normal coverage records, while `__llvm_coverage_names` is consumed by LLVM's instrumentation pipeline so `llvm-cov` can resolve hashes for unused functions.

## Risks

Dummy generic instances can produce confusing "unused instantiation" reports for library generics that are actually used downstream. The eligibility logic also depends on MIR coverage statements after optimization, so future MIR cleanup changes can alter what counts as missing own coverage.

## Test/Build Signals

Coverage builds should show unused but instrumented functions in reports. Determinism can be checked by stable ordering of emitted unused records. Regressions usually surface as missing dead functions in `llvm-cov`, fatal unresolved coverage-name hashes, or object/IR changes around `__llvm_coverage_names`.
