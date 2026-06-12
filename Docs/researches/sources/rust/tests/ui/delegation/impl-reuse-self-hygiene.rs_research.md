# Research: sources/rust/tests/ui/delegation/impl-reuse-self-hygiene.rs

## Purpose
This UI test covers implementation reuse syntax in experimental `fn_delegation` for `impl-reuse-self-hygiene`.
It focuses on copying trait impl members, rejecting invalid reuse sites, preserving hygiene, and
differentiating trait impls from inherent impls.

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 9: macro_rules! one_line_reuse { ($self:ident) => { reuse impl Trait for S1 { $self.0 } } }; line 15: macro_rules! one_line_reuse_expr { ($x:expr) => { reuse impl Trait for S2 { $x } } }; line 22: macro_rules! one_line_reuse_expr2 { ($x:expr) => { reuse impl Trait for s3!() { $x } } }
- declared items: trait Trait (line 3), fn foo (line 4), fn bar (line 5), struct S1 (line 8), macro one_line_reuse (line 9), struct S2 (line 14), macro one_line_reuse_expr (line 15), struct S3 (line 20), macro s3 (line 21), macro one_line_reuse_expr2 (line 22), fn main (line 27)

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
- source size signal: 27 lines
