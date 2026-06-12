# Research: sources/rust/compiler/rustc_passes/src/layout_test.rs

## Purpose
This file supports compiler-internal layout testing through `#[rustc_dump_layout(...)]`. It checks well-formedness and emits layout details such as size, alignment, backend representation, debug layout, and homogeneous aggregate classification.

## Important APIs/data structures
`test_layout` is the public entry point. `ensure_wf` proves a type is well-formed in a given `TypingEnv`. `dump_layout_of` performs the actual layout query and emits messages. `UnwrapLayoutCx` implements `LayoutOfHelpers`, `HasTyCtxt`, `HasTypingEnv`, and `HasDataLayout` so homogeneous aggregate logic can request nested layouts.

## Control flow
`test_layout` exits unless `rustc_attrs` is enabled. It scans all crate definitions for `RustcDumpLayout` attributes and restricts dumping to type aliases, enums, structs, and unions. `dump_layout_of` builds a post-analysis typing environment, gets the identity-instantiated type, verifies well-formedness, and then calls `tcx.layout_of`. On success it emits one span error per requested dump kind; on layout failure it emits the layout error string. Debug output normalizes the type before formatting.

## Dependencies
The file depends on HIR attributes, `DefKind`, type and layout queries, inference and trait obligation contexts, target data layout, and trait selection error reporting.

## Integration points
This is a testing utility rather than a query provider. It integrates with the compiler test suite by intentionally emitting errors containing layout facts that UI tests can snapshot.

## Risks
The pass emits span errors even on success, so it must only run under internal attributes. Well-formedness checking must happen before layout to avoid confusing layout failures. `UnwrapLayoutCx::handle_layout_err` panics for nested layout errors during homogeneous aggregate calculation, which is appropriate for test-only diagnostics but risky outside that context.

## Test/build signals
UI tests using `#![feature(rustc_attrs)]` and `#[rustc_dump_layout]` are the main signal. Build signals include successful trait obligation evaluation and consistent layout formatting across target data layouts.
