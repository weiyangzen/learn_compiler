# Research: sources/rust/tests/ui/derives/deriving-with-repr-packed-move-errors.rs

## Purpose
This UI test covers built-in or compiler-recognized derive behavior for `deriving-with-repr-packed-move-
errors` in the `derive` area. It verifies generated impls, diagnostics, hygiene, repr/packed interactions,
associated types, bounds, helper attributes, or runtime correctness of derived methods. Source comments add
this intent: Check that deriving builtin traits for a packed struct with non-Copy fields emits move errors
along with an additional diagnostic note explaining the reason See issue #117406 Packed + derives: additional
diagnostic should be emitted for each of Debug, PartialEq and PartialOrd

## Important APIs/Data Structures
- derive attributes: `Debug, PartialEq, Eq, PartialOrd, Ord, Hash, Clone, Default`
- declared items: struct StructA (line 13), impl StructA (line 26), fn fmt (line 27), struct StructB (line 34), impl Debug for StructB (line 36), fn fmt (line 37), impl PartialEq for StructB (line 43), fn eq (line 44), impl PartialOrd for StructB (line 51), fn partial_cmp (line 52), struct StructC (line 61), struct StructD (line 64); 8 more declarations

## Control Flow
The UI harness compiles this as an intentionally diagnostic-producing test. Annotated expectations record 21
diagnostic markers, with 21 errors, 0 warnings, 0 help markers, and 0 notes. The invalid or lint-triggering
constructs are expected to produce diagnostics rather than ICEs or silent acceptance.

## Dependencies
- imports: `use std::fmt::{Debug, Formatter, Result}`; `use std::cmp::Ordering`

## Integration Points
- Integrated as a rustc UI test in the `derives` area, with behavior driven by `//@` directives and inline expected-diagnostic comments.
- Connects to derive macro expansion, generated trait impls, trait obligation solving, and diagnostic span selection.

## Risks
- Diagnostic wording, span placement, or the number of emitted notes can drift when compiler internals change, requiring expectation updates while preserving the semantic check.
- Derive tests are sensitive to generated code shape, bounds inference, field order, packed-field moves, and changes to diagnostic suggestions.

## Test/Build Signals
- harness expectation: `compile-fail`
- expected diagnostics: 21 error markers, 0 warning markers, 0 help markers, 0 note markers
- source size signal: 96 lines
