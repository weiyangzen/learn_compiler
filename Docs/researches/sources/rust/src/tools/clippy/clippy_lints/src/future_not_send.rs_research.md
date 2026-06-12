# Research: sources/rust/src/tools/clippy/clippy_lints/src/future_not_send.rs

## Purpose
This file implements `FUTURE_NOT_SEND`, a nursery lint that checks non-closure functions returning opaque futures and reports futures that cannot be proven `Send`, while allowing generic top-level `T: Send` uncertainty.

## Important APIs/Data Structures
`FutureNotSend` is a `LateLintPass`. `TyParamAtTopLevelVisitor` identifies whether an obligation failure is only about a top-level type parameter or suitable projection. The pass uses `ObligationCtxt` to register and evaluate the `Send` bound on the returned future type.

## Control Flow
`check_fn` skips closures, obtains the return type, and proceeds only for opaque return types whose explicit self bounds include `Future`. It looks up the `Send` trait, creates an inference context, registers a `ret_ty: Send` obligation, and evaluates obligations with ambiguity as error. If every failure is a top-level generic-parameter/projection uncertainty, the future is treated as acceptable; otherwise a diagnostic reports async-await cause notes and missing trait implementations.

## Dependencies
The implementation depends on rustc opaque type metadata, future lang item lookup, diagnostic item lookup for `Send`, trait selection obligations, async-await error reporting helpers, and type visitation.

## Integration Points
This is a standalone Clippy late lint pass. It complements compiler diagnostics by warning library authors at the function return site instead of waiting for downstream executor use.

## Risks
The generic-parameter allowance is subtle: it must avoid false positives for conditionally `Send` generic futures while still catching concrete `Rc<T>`-style captures. Trait solver behavior and opaque future internals are compiler-sensitive.

## Test/Build Signals
Tests should cover async functions capturing `Rc`, `Arc`, generic parameters, associated type projections, non-async opaque futures, closures, and diagnostics that point at await causes. Build breakage is likely if trait obligation APIs or opaque `AliasTy` shapes change.
