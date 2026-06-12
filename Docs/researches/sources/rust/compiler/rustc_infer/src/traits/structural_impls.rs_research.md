# Research: sources/rust/compiler/rustc_infer/src/traits/structural_impls.rs

## Purpose
This file provides custom `Debug` implementations for trait-related wrapper types. It controls how normalized values, obligations, and mismatched projection errors appear in logs and diagnostics.

## Important APIs/Data Structures
The implementations cover `Normalized<T>`, `traits::Obligation<O>`, and `traits::MismatchedProjectionTypes`. The obligation formatter conditionally includes cause and parameter environment when `verbose_internals` is enabled.

## Control Flow
Formatting is straightforward: `Normalized` prints value and obligations, `MismatchedProjectionTypes` prints the wrapped type error, and `Obligation` chooses between verbose and compact formats by querying `ty::tls`.

## Dependencies
The file depends on `std::fmt`, `rustc_middle::ty::tls`, and trait/project types from the local crate.

## Integration Points
Tracing, debug assertions, compiler logs, and diagnostic internals use these formatters whenever the relevant types are printed with `{:?}`.

## Risks
Verbose formatting consults thread-local type context; formatting in unusual contexts must tolerate the TLS path used here. Changing compact formatting can affect tests that assert debug output or developer workflows relying on logs.

## Test/Build Signals
Signals are mostly compile-time and logging-related. Any UI or debug-output tests using these representations would catch formatting changes.
