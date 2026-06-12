# Research: sources/rust/tests/ui/delegation/glob-non-fn.rs

## Purpose
This UI test covers glob-style `reuse` in experimental `fn_delegation` for `glob-non-fn`. It verifies how a
reuse glob expands against traits, impls, paths, conflicts, overrides, and invalid non-function or non-impl
targets. Source comments add this intent: Explicit definitions for non-delegatable items.

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 20: reuse Trait::* { &self.0 }; line 29: reuse Trait::* { &self.0 }
- declared items: trait Trait (line 3), fn method (line 4), const CONST (line 5), type Type (line 6), type method (line 8), impl Trait for u8 (line 11), fn method (line 12), const CONST (line 13), type Type (line 14), type method (line 15), struct Good (line 18), impl Trait for Good (line 19); 6 more declarations

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 6
diagnostic markers, with 6 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `fn_delegation`

## Integration Points
- Integrated as a rustc UI test in the `delegation glob reuse` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 6 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 37 lines
