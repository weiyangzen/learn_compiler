# Research: sources/rust/tests/ui/derives/coercepointee/deriving-coerce-pointee-neg.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `deriving-coerce-pointee-neg` in the
`coercepointee` area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions, associated
types, bounds, helper attributes, or runtime correctness of derived methods.

## Important APIs/Data Structures
- feature gates: `derive_coerce_pointee`, `arbitrary_self_types`
- derive attributes: `CoercePointee`
- declared items: enum NotStruct (line 11), struct NoField (line 18), struct NoFieldUnit (line 25), struct NoGeneric (line 32), struct AmbiguousPointee (line 37), struct TooManyPointees (line 43), struct NotTransparent (line 47), struct NoMaybeSized (line 54), struct PointeeOnField (line 61), struct PointeeInTypeConstBlock (line 69), struct UhOh (line 72), struct PointeeInConstConstBlock (line 82); 15 more declarations

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 21
diagnostic markers, with 21 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `derive_coerce_pointee`, `arbitrary_self_types`
- imports: `extern crate core`; `extern crate malicious_macro`; `use std::marker::CoercePointee`

## Integration Points
- Integrated as a rustc UI test in the `derives` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- directives: `//@ proc-macro: malicious-macro.rs`
- harness expectation: `compile-fail`
- expected diagnostics: 21 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 168 lines
