# Research: sources/rust/compiler/rustc_lint/src/non_fmt_panic.rs

## Purpose

This file implements the future-incompatible `non_fmt_panics` lint for Rust 2021 panic macro consistency. It warns on single-argument `panic!` and `unreachable!` expansions where the argument is not treated as a format string in older editions but would be interpreted as one in Rust 2021.

## Important APIs and Data Structures

The pass is `NonPanicFmt`. It inspects HIR calls resolved to panic-related lang or diagnostic items. Local helper diagnostics include `PanicMessageNotLiteral`; shared payloads are `NonFmtPanicUnused` and `NonFmtPanicBraces`. It uses `rustc_parse_format::Parser` to detect placeholders, type queries to decide `Display`/`Debug` suggestions, and macro hygiene APIs to recover call spans.

## Control Flow

`check_expr` recognizes one-argument panic and unreachable expansion functions. `check_panic` distinguishes literal string arguments from non-literals. Non-literals produce suggestions such as removing `format!`, adding `"{}"` or `"{:?}"`, or using `std::panic::panic_any`. Literal strings go through `check_panic_str`, which parses braces and format arguments and emits either unused-placeholder or brace diagnostics.

## Dependencies

Dependencies include HIR, lang items, diagnostic names, inference and trait selection for formatting traits, format parsing, spans, and macro expansion data.

## Integration Points

The lint is emitted from late linting after macro expansion and type checking. It cooperates with edition migration metadata and diagnostic payloads from `lints.rs`.

## Risks

Macro span recovery is the main risk; bad spans can create invalid suggestions. Trait-suggestion logic must avoid overclaiming formatting support. Format parsing must respect raw-string style.

## Test/Build Signals

Build validates lang item and parser APIs. UI tests should cover literal braces, real placeholders, non-literal values, `format!`, `panic_any`, `unreachable!`, nested macros, external macros, and Rust 2021 migration behavior.
