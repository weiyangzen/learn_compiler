# Research: sources/rust/tests/ui/delegation/impl-reuse-non-reuse-items.rs

## Purpose
This UI test covers implementation reuse syntax in experimental `fn_delegation` for `impl-reuse-non-reuse-
items`. It focuses on copying trait impl members, rejecting invalid reuse sites, preserving hygiene, and
differentiating trait impls from inherent impls.

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 22: reuse impl Trait for S { &self.0 }
- declared items: mod non_delegatable_items (line 3), trait Trait (line 4), fn method (line 5), const CONST (line 6), type Type (line 7), type method (line 9), struct F (line 12), impl Trait for F (line 13), fn method (line 14), const CONST (line 15), type Type (line 16), type method (line 17); 2 more declarations

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 6
diagnostic markers, with 6 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `fn_delegation`

## Integration Points
- Integrated as a rustc UI test in the `delegation impl reuse` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 6 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 31 lines
