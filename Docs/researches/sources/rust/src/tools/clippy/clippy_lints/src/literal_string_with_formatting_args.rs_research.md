# Research: sources/rust/src/tools/clippy/clippy_lints/src/literal_string_with_formatting_args.rs

## Purpose
This file implements `LITERAL_STRING_WITH_FORMATTING_ARGS`, a nursery lint that reports ordinary string literals containing formatting placeholders outside formatting macros. It catches likely mistakes such as passing `"{x:?}"` to APIs that do not format it.

## Important APIs/Data Structures
The pass is `LiteralStringWithFormattingArg`. It uses `rustc_parse_format::Parser` in `ParseMode::Format` to identify `Piece::NextArgument` placeholders. `emit_lint` filters named placeholders against MIR debug info to ensure the name corresponds to a local variable.

## Control Flow
`check_expr` filters out expanded, dummy, non-string, and proc-macro expressions. It computes quote/raw-string offset, parses the literal content, recovers from parser errors by advancing past invalid spans, and records spans for placeholders other than bare `{}`. Named placeholders are retained only if their name exists as a local; format specifier-only placeholders like `{:?}` are also accepted. Unicode escape patterns are skipped. `emit_lint` reports singular or plural messages based on retained spans.

## Dependencies
Dependencies include HIR expressions, AST string literal kinds, rustc format parser, identifier validation, MIR enclosing lookup, proc-macro detection, byte-position span construction, and Clippy diagnostics.

## Integration Points
`lib.rs` registers `LiteralStringWithFormattingArg` as a late pass. It relies on MIR debug info being available through `enclosing_mir` for local-name validation.

## Risks
Format parsing over arbitrary strings can encounter errors, so the implementation uses recovery and may miss malformed cases. Local-name validation depends on debug info and intentionally suppresses unknown named placeholders. Raw string offset handling must remain aligned with span construction.

## Test/Build Signals
Tests should cover named captures, positional/specifier placeholders, bare `{}` suppression, invalid format strings, raw strings, Unicode escapes, missing locals, macro/proc-macro expansions, and plural diagnostics. Build signals include access to enclosing MIR and format parser APIs.
