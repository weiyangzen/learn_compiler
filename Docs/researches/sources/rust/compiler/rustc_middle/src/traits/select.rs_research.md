# Research: sources/rust/compiler/rustc_middle/src/traits/select.rs

## Purpose

`traits/select.rs` defines shared trait candidate-selection result types and caches. It documents rustc's selection ambiguity model and enumerates the possible sources that can satisfy a trait obligation.

## Important APIs/Data Structures

`SelectionCache` and `EvaluationCache` are dependency-tracked cache aliases over trait predicates and environments. `SelectionCandidate` enumerates candidate kinds such as sized/builtin, transmutability, param, impl, auto impl, projection, closure/coroutine/future/iterator, fn pointer, trait alias, object, upcasting, unsizing, and no-drop candidates. `EvaluationResult` records ordered success, success modulo regions or opaque types, ambiguity, stack-dependent ambiguity, and error. `OverflowError` distinguishes reported errors from canonical overflow.

## Control Flow

Selection code elsewhere assembles candidates, then returns one `SelectionCandidate` or ambiguity/error. `EvaluationResult` ordering is significant: combining a list of evaluations can use the maximum result. Helper methods answer whether an obligation must apply considering regions, must apply modulo regions, may apply, or depends on the recursion stack. `OverflowError` converts into `SelectionError`.

## Dependencies

The module depends on `WithDepNodeCache`, trait predicates, `DefId`, `AliasBoundKind`, `ErrorGuaranteed`, and the parent module's `SelectionError`/`SelectionResult`.

## Integration Points

Trait resolution uses this file as the vocabulary for selection and evaluation. Query and fulfillment code store results in the cache aliases. Downstream confirmation code interprets the chosen `SelectionCandidate` to generate nested obligations, builtin behavior, projection behavior, or object/supertrait behavior.

## Risks

The ordering of `EvaluationResult` is semantically important and must not be changed casually. Adding candidate variants requires updates in assembly, winnowing, confirmation, diagnostics, and caching behavior. Stack-dependent ambiguity is deliberately not trivially cacheable, so misuse can produce incorrect answers in recursive trait scenarios.

## Test/Build Signals

Build signals include exhaustive matches in trait selection and confirmation code. Test signals should include ambiguity with inference variables, param vs blanket impl behavior, projection and where-clause precedence, region-only ambiguity, recursive obligations, closure/coroutine trait impls, object and upcasting candidates, and overflow diagnostics.
