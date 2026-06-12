# Research: sources/rust/compiler/rustc_ty_utils/src/errors.rs

## Purpose
This file defines diagnostic types emitted by `rustc_ty_utils`, especially for generic constant complexity, drop checking overflow, ABI item mismatches, SIMD layout errors, and opaque type misuse.

## Important APIs/Data Structures
Diagnostics include `NeedsDropOverflow`, `GenericConstantTooComplex`, `UnexpectedFnPtrAssociatedItem`, `NonPrimitiveSimdType`, `DuplicateArg`, and `NotParam`. `GenericConstantTooComplexSub` is a subdiagnostic enum with labels for unsupported generic const operations.

## Control Flow
The file is declarative: derive macros from `rustc_macros` generate diagnostic emission implementations. Other modules construct these structs/enums and pass them to the diagnostic context.

## Dependencies
It depends on `rustc_errors` diagnostic codes, `rustc_macros::{Diagnostic, Subdiagnostic}`, `rustc_middle::ty`, and `rustc_span::Span`.

## Integration Points
`consts.rs` uses `GenericConstantTooComplex` and its subdiagnostics. Other ty-utils modules use the remaining diagnostics for needs-drop, ABI, SIMD, and opaque type validation.

## Risks
Diagnostic field names and attributes are part of fluent message lookup. Incorrect spans or labels reduce usability, and changing diagnostic codes or messages can require UI test updates.

## Test/Build Signals
UI tests with `.stderr` baselines validate these diagnostics. Build signals include successful macro expansion and fluent diagnostic key resolution.
