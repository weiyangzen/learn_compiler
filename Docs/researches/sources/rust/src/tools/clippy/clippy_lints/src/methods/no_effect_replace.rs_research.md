# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/no_effect_replace.rs

## Purpose
This helper implements `NO_EFFECT_REPLACE`, warning when string replacement methods replace text with the same text, such as `"abc".replace("a", "a")` or equivalent expressions.

## Important APIs/Data Structures
- `check(cx, expr, arg1, arg2)` is called for `replace` and `replacen`.
- Receiver type is validated as `str` or `String`.
- `lit_string_value` normalizes string and character literals into `String`.
- `SpanlessEq` compares non-literal expressions while ignoring spans.

## Control Flow
The check first rejects receivers that are not string/string-slice types. It then handles literal arguments: if the first replacement argument is a string or char literal and the second is a string literal with the same value, it lints. If that path does not fire, it uses `SpanlessEq` to detect equivalent expressions for the two arguments and lints the whole method call.

## Dependencies
The helper depends on rustc AST literal kinds, HIR expression kinds, `LangItem::String`, Clippy's `SpanlessEq`, diagnostic helpers, `LateContext`, and the `NO_EFFECT_REPLACE` lint from the parent module.

## Integration Points
`mod.rs` invokes this helper for `.replace(arg1, arg2)` and `.replacen(arg1, arg2, _)`. In the `.replace` case, the dispatcher may also invoke `collapsible_str_replace` afterward when MSRV allows it.

## Risks
Literal normalization accepts `char` for the search argument and string for the replacement argument, matching valid replace-style APIs. `SpanlessEq` may catch more complex equal expressions, but semantic equivalence beyond syntactic spanless equality is not attempted. The check deliberately avoids non-string receivers.

## Test/Build Signals
Tests should cover string/string equality, char/string equality, `replacen`, equivalent variable expressions, different literals that should not lint, and non-string `replace` methods. Build signals include AST literal matching and `SpanlessEq` API compatibility.

