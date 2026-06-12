# Research: sources/rust/src/tools/clippy/clippy_lints/src/useless_concat.rs

## Purpose
This file implements `USELESS_CONCAT`, a complexity lint for `concat!` macro invocations with fewer than two meaningful arguments.

## Important APIs/Data Structures
- `UselessConcat` is a late lint pass.
- Detection uses macro backtraces, tokenization of the original macro source, and literal/identifier counting.

## Control Flow
`check_expr` only considers expanded string literals whose root macro call is the core `concat!` macro. It retrieves the original call text, verifies it is a local `concat!(...)` invocation, tokenizes it, rejects macro-definition contexts and multiple literals/commas, and emits a machine-applicable replacement with the resulting string literal when only the macro identifier and one literal-like argument are present.

## Dependencies
It depends on Clippy macro utilities, source snippets, tokenization with text, rustc lexer token kinds, AST literal kinds, and the `macro_concat` diagnostic item.

## Integration Points
The lint operates on macro-expanded expressions but uses macro backtrace and source text to rewrite the original invocation. It complements rustc macro expansion by validating local source ownership.

## Risks
Token-level parsing is conservative and can bail out on dollars or complex token streams. The suggestion uses the expanded string literal value, which is safe for simple cases but intentionally avoids complex concat inputs.

## Test/Build Signals
Tests should cover one-argument concat, zero/boolean/literal cases, multiple arguments, nested or foreign macros, macro definitions, and odd spacing. Build signals involve macro backtrace or rustc lexer token changes.
