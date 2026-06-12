# Research: sources/rust/tests/ui/delegation/impl-reuse-bad-path.rs

## Purpose
This UI test covers implementation reuse syntax in experimental `fn_delegation` for `impl-reuse-bad-path`. It
focuses on copying trait impl members, rejecting invalid reuse sites, preserving hygiene, and differentiating
trait impls from inherent impls.

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 5: reuse impl unresolved for S { self.0 }; line 10: reuse impl T for unresolved { self.0 }; line 20: reuse impl Trait for S { self.0 }; line 25: reuse impl TraitModule for S { self.0 }
- declared items: mod unresolved (line 3), struct S (line 4), trait T (line 9), mod wrong_entities (line 15), trait T (line 16), struct Trait (line 17), struct S (line 18), mod TraitModule (line 24), fn main (line 30)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 8
diagnostic markers, with 8 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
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
- expected diagnostics: 8 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 30 lines
