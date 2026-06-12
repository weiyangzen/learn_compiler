# Research: sources/rust/tests/ui/delegation/recursive-delegation-errors.rs

## Purpose
This UI test exercises experimental `fn_delegation` behavior for `recursive-delegation-errors`. It validates
parser support, generated delegated calls, receiver/target expressions, macro interaction, recursion handling,
renaming, or unsupported syntax diagnostics depending on the constructs in the file.

## Important APIs/Data Structures
- feature gates: `fn_delegation`
- delegation reuse sites: line 4: reuse foo;; line 10: reuse foo as bar;; line 12: reuse bar as foo;; line 17: reuse foo as foo1;; line 19: reuse foo1 as foo2;
- declared items: mod first_mod (line 3), mod second_mod (line 9), mod third_mod (line 16), mod fourth_mod (line 31), trait Trait (line 32), mod fifth_mod (line 42), trait GlobReuse (line 47), fn main (line 58)

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 22
diagnostic markers, with 21 errors, 1 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- nightly feature gates: `fn_delegation`

## Integration Points
- Integrated as a rustc UI test in the `delegation` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects directly to the `fn_delegation` parser, AST/HIR lowering, name resolution, method lookup, generic argument synthesis, and generated call type checking.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- The test depends on unstable features, so parser or feature-gate changes can affect both accepted syntax and diagnostic order.
- Delegation tests are sensitive to hygiene, `Self` handling, generic parameter ordering, receiver coercions, and trait-vs-inherent method selection.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 21 error markers, 1 warning markers, 0 help markers, 0 note markers
- source size signal: 58 lines
