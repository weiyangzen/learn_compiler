# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/needless_as_bytes.rs

## Purpose
This helper implements `NEEDLESS_AS_BYTES`, warning on string method chains such as `.as_bytes().len()`, `.bytes().len()`, `.as_bytes().is_empty()`, or `.bytes().is_empty()` where `len()` or `is_empty()` can be called directly on the string.

## Important APIs/Data Structures
- `check(cx, prev_method, method, prev_recv, span)` is the entry point.
- `expr_ty_adjusted(prev_recv).peel_refs()` determines whether the original receiver is `String` or `str`.
- `Sugg::hir_with_context` builds a source-preserving receiver suggestion.
- `span_lint_and_sugg` emits a direct replacement for the whole method-chain span.

## Control Flow
The check inspects the adjusted type of the receiver before `.as_bytes()` or `.bytes()`. If that type is `String` or `str`, it constructs a suggestion of the form `<receiver>.<method>()`, where `method` is `len` or `is_empty`. Applicability starts as `MachineApplicable` but can be downgraded by snippet extraction.

## Dependencies
It depends on `clippy_utils` diagnostics and suggestion helpers, `MaybeDef` type predicates for diagnostic/lang item checks, `rustc_hir::LangItem::String`, `LateContext`, and `rustc_span::Symbol`.

## Integration Points
`mod.rs` invokes this helper from `.len()` and `.is_empty()` branches when the receiver method call is `.as_bytes()` or `.bytes()`. The dispatcher supplies the previous method symbol, final method symbol, original receiver, and full expression span.

## Risks
The lint assumes direct string `len()` and `is_empty()` preserve semantics, which is true because string `len()` is byte length. Suggestion quality depends on source snippets for the receiver and expression context. The check deliberately only handles string/string-slice receivers, avoiding arbitrary byte iterators or byte slices.

## Test/Build Signals
UI tests should cover `String`, `&String`, `str`, `&str`, `.as_bytes()`, `.bytes()`, `.len()`, and `.is_empty()`, including macro-generated receivers that should be filtered by the dispatcher. Build signals are mostly type API compatibility and successful use of `Sugg`.

