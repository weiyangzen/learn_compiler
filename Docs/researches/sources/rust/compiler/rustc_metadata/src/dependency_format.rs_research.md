# Research: sources/rust/compiler/rustc_metadata/src/dependency_format.rs

## Purpose

This module computes how each upstream crate should be linked for each requested crate type: static, dynamic, included from a dylib, or not linked. It prevents duplicate crate linkage and validates panic-runtime compatibility.

## Important APIs/data structures

`calculate(tcx)` returns `Dependencies`, mapping each requested `CrateType` to a `DependencyList`. `calculate_type` implements the selection algorithm. `add_library` records required dynamic/static linkage and detects conflicts. `attempt_static` tries the all-rlib path. `activate_injected_dep` activates injected dependencies such as panic runtimes. `verify_ok` validates panic runtime and panic strategy constraints.

## Control flow

For each crate type, the module chooses a preferred linkage from crate type and session options. Static preference first attempts all-static linking; hard static outputs emit rlib-required errors if that fails. Dynamic fallback greedily registers available dylibs and their dependency formats, then fills remaining unconditional dependencies statically. It activates injected panic runtimes and verifies requested artifacts are available in the selected formats.

Finally, `verify_ok` checks immediate-abort compatibility, rejects multiple panic runtimes, ensures the selected runtime matches the session panic strategy, and validates dependent crates' panic and panic-in-drop strategies.

## Dependencies

The module uses `TyCtxt`, crate source/kind queries, `rustc_middle::middle::dependency_format::{Dependencies, DependencyList, Linkage}`, `rustc_session` crate-type and linkage preferences, `CStore`, and diagnostics from `errors.rs`.

## Integration points

The linker/backend consumes the computed dependency list. The module depends on crate loading having already found all candidate rlibs/dylibs and injected required runtime crates in `creader`.

## Risks

The greedy dynamic algorithm is heuristic and can reject graphs with complex mixed static/dynamic availability. Incorrect conflict detection can produce duplicate symbols or over-conservative errors. Panic runtime activation must align with `creader` injection or final artifacts can miss required runtime code.

## Test/build signals

UI and run-make tests covering rlib/dylib mixing, static CRT, panic runtimes, `prefer-dynamic`, proc macros, and missing crate formats are the key behavioral signals. `cargo check -p rustc_metadata` catches query/API drift.
