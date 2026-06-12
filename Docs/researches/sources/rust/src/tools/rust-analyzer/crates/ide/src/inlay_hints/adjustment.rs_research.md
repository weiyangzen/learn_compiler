# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/inlay_hints/adjustment.rs

## Purpose
This file implements adjustment inlay hints for compiler-inserted coercions such as deref, borrow, raw pointer borrow, pointer casts, and never-to-any coercions. It makes otherwise implicit expression adjustments visible either as prefix-style hints like `&*` or postfix-style hints like `.*`, depending on configuration.

## Important APIs/Data Structures
The main API is `pub(super) fn hints(...) -> Option<()>`, which appends `InlayHint` values to the accumulator for one `ast::Expr`. It relies on `hir::Adjustment`, `hir::Adjust`, `AutoBorrow`, `PointerCast`, `OverloadedDeref`, and `Safety` to classify semantic adjustments. It uses `InlayHintsConfig` fields including `adjustment_hints`, `adjustment_hints_mode`, `adjustment_hints_hide_outside_unsafe`, and `adjustment_hints_disable_reborrows`. `InlayHintLabelPart` carries detailed lazy markdown tooltips, and lazy text edits are built with `TextEditBuilder`.

## Control Flow
The pass first rejects disabled modes, paren expressions, non-standalone block expressions, and expressions outside unsafe blocks when configured. It descends into attribute-expanded syntax, asks semantic analysis for `expr_adjustments`, optionally removes deref-plus-ref reborrow pairs, and suppresses duplicate block/if/match reborrow hints. It then computes prefix/postfix rendering and parenthesis needs, iterates adjustments in forward or reverse order, maps supported adjustment kinds to labels and tooltips, and creates before/after hints. Text edits are only offered for prefix-renderable adjustments that do not include non-syntaxable casts or never-to-any coercions.

## Dependencies
The file depends on HIR type adjustment data from `hir`, famous definitions and semantic access through `FamousDefs`, lazy edits from `ide_db::text_edit`, and syntax precedence information from `syntax::ast::prec::ExprPrecedence`. It also depends on shared inlay hint types and configuration from the `crate::inlay_hints` surface.

## Integration Points
The parent inlay hint traversal calls this for expressions. Its hints use `InlayKind::Adjustment` and set `resolve_parent` to the source expression range so later resolution can find related hints. Lazy tooltips use `HirDisplay` and the supplied `DisplayTarget` to render source and target types.

## Risks
Parenthesis decisions are sensitive to Rust expression precedence, so missed cases can display misleading prefix/postfix hints or generate invalid edits. The reborrow suppression is sequence-based and can hide useful information if HIR adjustment ordering changes. Pointer and never coercions deliberately avoid edits, so the UI must tolerate hints without code actions. Attribute expansion and macro-origin expressions can make source ranges harder to reason about.

## Test/Build Signals
Inline tests cover enabled and disabled modes, postfix rendering, reborrow suppression, overloaded deref, pointer/never coercions, edits, and unsafe-only behavior. Useful verification targets are the rust-analyzer ide crate tests that include `inlay_hints::adjustment`.
