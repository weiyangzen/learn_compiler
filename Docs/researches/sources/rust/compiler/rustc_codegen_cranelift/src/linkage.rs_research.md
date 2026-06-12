# Research: sources/rust/compiler/rustc_codegen_cranelift/src/linkage.rs

## Purpose
This file maps rustc linkage and visibility decisions to Cranelift module linkage values for functions, mono items, and statics.

## Important APIs/Data Structures
`get_clif_linkage` converts a `MonoItem`, HIR `Linkage`, `Visibility`, and compiler-builtins flag into a Cranelift `Linkage`. `get_static_linkage` examines `TyCtxt::codegen_fn_attrs` and reachability to choose static data linkage.

## Control Flow
The mapping is direct pattern matching. External default symbols export unless they are compiler builtins, which become hidden. Internal symbols become local, hidden visibility becomes hidden, and weak symbols become preemptible. Statics first honor explicit `#[linkage]`, then fall back to reachability.

## Dependencies
It depends on `rustc_hir::attrs::Linkage`, `rustc_middle::mono::Visibility`, `MonoItem`, `TyCtxt`, `DefId`, and the Cranelift `Linkage` type from the local prelude.

## Integration Points
The module is used by codegen when declaring functions and data in a Cranelift module. It forms a boundary between rustc's symbol model and Cranelift object/JIT declaration semantics.

## Risks
Unsupported combinations panic with the mono item and linkage tuple, so new rustc linkage variants or visibility cases require updates here. Compiler-builtins are deliberately hidden to avoid duplicate exported runtime symbols.

## Test/Build Signals
Symbol visibility tests, compiler-builtins builds, static exports, weak linkage tests, and object inspection are the main signals. Linker duplicate symbol errors or missing exported symbols indicate regressions.
