# Research: sources/rust-clippy/clippy_lints/src/format_push_string.rs

## Purpose

`format_push_string.rs` detects `format!(...)` results appended to an existing `String`, where `write!` can avoid an intermediate heap allocation.

## Important APIs/Data Structures

The pass is `FormatPushString`, constructed with shared `FormatArgsStorage`. `FormatSearchResults` distinguishes a direct `format!` argument, where a replacement can be suggested, from nested `format!` calls inside `if` or `match` arms, where labels and help are safer.

## Control Flow

`check_expr` matches either `String::push_str` method calls or `+=` on a `String`. It verifies `std` or `core` availability for the `fmt::Write` note, then calls `find_formats` on the appended argument. Direct cases produce a `let _ = write!(recv, args)` suggestion; nested cases label the inner format macro spans and emit help.

## Dependencies

Dependencies include format macro recovery helpers, `format_args_inputs_span`, snippet utilities, `std_or_core`, diagnostic item symbols, HIR `AssignOpKind`, method-call resolution, `LangItem::String`, and late lint context type information.

## Integration Points

This lint shares format-argument storage with the format lint family and plugs into Clippy's late expression pass. It also depends on rustc type checking to distinguish string append operations from arbitrary `push_str`-like calls.

## Risks

Suggestion risk comes from the semantic difference between `format!` returning `String` and `write!` returning `Result`. Nested control-flow cases cannot be automatically rewritten. Trait import detection is not precise, so the diagnostic always notes that `fmt::Write` may need importing.

## Test/Build Signals

Tests should cover `push_str`, `+=`, borrowed `format!`, blocks around arguments, nested `if`/`match`, non-String receivers, unavailable std/core contexts, and suggestion applicability for direct replacements.
