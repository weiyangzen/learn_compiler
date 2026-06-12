# Research: sources/rust/tests/ui/deref/box-pattern-trait-object-cannot-deref.rs

## Purpose
This UI test checks dereference, deref coercion, or `Deref`/`DerefMut` semantics for `box-pattern-trait-
object-cannot-deref`. It focuses on method lookup, loop desugaring, trait objects, pinning, callable dyn
traits, slices, fn type targets, or diagnostics for invalid dereferences. Source comments add this intent:
Regression test for https://github.com/rust-lang/rust/issues/4972

## Important APIs/Data Structures
- feature gates: `box_patterns`
- declared items: trait MyTrait (line 5), fn dummy (line 6), enum TraitWrapper (line 9), fn get_tw_map (line 13), fn main (line 19)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 1
diagnostic markers, with 1 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `box_patterns`

## Integration Points
- Integrated as a rustc UI test in the `deref` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to autoderef/autoref, method probe, coercion, trait object, and pin-related type checking paths.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 1 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 19 lines
