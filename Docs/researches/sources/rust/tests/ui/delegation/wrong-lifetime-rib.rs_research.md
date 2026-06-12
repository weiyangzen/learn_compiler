# Research: sources/rust/tests/ui/delegation/wrong-lifetime-rib.rs

## Purpose
This UI test exercises experimental `fn_delegation` behavior for `wrong-lifetime-rib`. It validates parser
support, generated delegated calls, receiver/target expressions, macro interaction, recursion handling,
renaming, or unsupported syntax diagnostics depending on the constructs in the file.

## Important APIs/Data Structures
- feature gates: `fn_delegation`, `type_info`
- delegation reuse sites: line 11: reuse None::<&()>;; line 17: reuse foo::<&&&&&&&&&&()> as foo1;; line 18: reuse foo::<&std::borrow::Cow<'_, &()>> as foo2;; line 27: reuse<<<&Project> :: Ty> :: Ty as Iterator>::next;
- declared items: mod ice_156342 (line 6), impl Trait (line 9), fn foo (line 15), mod ice_156758 (line 21), trait X (line 22), type Project (line 23), type Ty (line 24), impl X (line 26), fn main (line 32)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 4
diagnostic markers, with 4 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `fn_delegation`, `type_info`
- imports: `use std::mem::type_info::Trait`

## Integration Points
- Integrated as a rustc UI test in the `delegation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- directives: `//@ edition:2024`
- harness expectation: `compile-fail`
- expected diagnostics: 4 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 32 lines
