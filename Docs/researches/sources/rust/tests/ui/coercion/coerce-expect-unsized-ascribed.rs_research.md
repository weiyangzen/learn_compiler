# Research: sources/rust/tests/ui/coercion/coerce-expect-unsized-ascribed.rs

## Purpose
This source is a focused Rust UI regression for type coercion, unsizing, reborrow, and least-upper-bound behavior. It targets coerce expect unsized ascribed, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Compiler-facing constructs include `unsizing coercions`, `dynamic trait objects`, `box/smart pointer coercions`, `function item or pointer coercions`. It contains about 5 closure expression(s), which are the main behavioral data structures for capture and call-trait inference. Enabled unstable features: `type_ascription`.

## Control Flow
The test enters through `main`; then builds closure values, applies expected type or trait obligations, and then calls or stores them to force inference; then lets expression typing attempt coercions at argument, return, assignment, array, or LUB sites; then expects 14 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Imports: `std::fmt::Debug`. Feature gates: `type_ascription`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for type coercion, unsizing, reborrow, and least-upper-bound behavior. Coercion integration points include expected-type propagation, autoderef/autoref, unsizing, trait object normalization, and LUB computation.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Closure tests are sensitive to capture precision, last-use analysis, auto-trait derivation, and the selected call trait. Coercion behavior is affected by expected-type propagation order and may change when inference fallback or trait object rules change.

## Test/Build Signals
Inline annotations request 14 error(s), 0 warning(s), and 0 note/help marker(s).
