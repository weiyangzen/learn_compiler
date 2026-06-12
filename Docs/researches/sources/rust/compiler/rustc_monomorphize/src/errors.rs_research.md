# Research: sources/rust/compiler/rustc_monomorphize/src/errors.rs

## Purpose
This file defines diagnostics emitted by monomorphization collection, mono-time checks, graph checks, and related codegen preparation paths.

## Important APIs and Data Structures
Each diagnostic struct derives `rustc_macros::Diagnostic` and uses attributes for messages, notes, labels, help text, and primary spans. Important diagnostics include `RecursionLimit`, `NoOptimizedMir`, `LargeAssignmentsLint`, `SymbolAlreadyDefined`, `CouldntDumpMonoStats`, `EncounteredErrorWhileInstantiating`, `EncounteredErrorWhileInstantiatingGlobalAsm`, `StartNotFound`, ABI diagnostics, and `StaticInitializerCyclic`.

## Control Flow
The file itself contains no runtime control flow. Other modules instantiate these structs and pass them to diagnostic contexts with `emit_err`, `emit_fatal`, `emit_note`, or lint emission APIs.

## Dependencies
It depends on `rustc_middle::ty::{Instance, Ty}`, `rustc_span::{Span, Symbol}`, and the diagnostic derive macro. ABI diagnostics carry type and target-feature information, while graph diagnostics carry static-cycle spans and target names.

## Integration Points
`collector.rs` uses recursion, missing MIR, start, and instantiation-context diagnostics. `move_check.rs` uses `LargeAssignmentsLint`. `abi_check.rs` uses ABI vector, target-feature, and unsized-parameter diagnostics. `graph_checks/statics.rs` uses `StaticInitializerCyclic`.

## Risks
Diagnostic field names are referenced by fluent strings in attributes; renaming fields without updating messages breaks diagnostics. Incorrect `primary_span` or labels reduce error usefulness for post-monomorphization failures. Lifetime parameters on type-bearing diagnostics must match the carried `Ty`/`Instance` values.

## Test and Build Signals
UI tests should assert these diagnostics and labels. Build signals include diagnostic macro expansion success and compile errors if message attributes reference missing fields.
