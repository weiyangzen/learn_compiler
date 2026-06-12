# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/manual_str_repeat.rs

## Purpose
Detects manual string repetition using `iter::repeat(...).take(n).collect::<String>()` and suggests `str::repeat`.

## Important APIs/Data Structures
`RepeatKind` distinguishes string-like values from character literals. `get_ty_param` extracts ADT generic parameters, and `parse_repeat_arg` recognizes string literals, chars, `String`, boxed `str`, `Cow<str>`, `str`, and references to string types.

## Control Flow
`check` matches `repeat(arg)` as the receiver of `take`, confirms the final `collect` type is `String`, confirms `take` is an `Iterator` method, parses the repeat argument kind, and requires consistent syntax contexts across the chain. It builds a string value snippet, converting char literals to string literals where possible, and emits `MANUAL_STR_REPEAT` with `value.repeat(count)`.

## Dependencies
Uses Clippy diagnostics, snippets, suggestion helpers, diagnostic item resolution, HIR expressions, lang items, type inspection, and spans.

## Integration Points
Called from method-chain linting around `collect` after `take`. Emits the parent lint `MANUAL_STR_REPEAT`.

## Risks
Char-to-string conversion must preserve quotes and escapes. Cross-context spans are rejected to avoid macro hygiene issues.

## Test/Build Signals
Tests should include string literals, char literals including quote characters, `String`, `Box<str>`, `Cow<str>`, references, macro contexts, and non-String collects.
