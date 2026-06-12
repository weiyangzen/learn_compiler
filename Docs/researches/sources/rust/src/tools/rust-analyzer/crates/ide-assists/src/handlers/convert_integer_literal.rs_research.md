# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/convert_integer_literal.rs

## Purpose
This handler offers grouped assists that convert an integer literal between binary, octal, decimal, and hexadecimal bases while preserving any type suffix.

## Important APIs/Data Structures
- `convert_integer_literal(acc, ctx)` is the only handler.
- It uses `ast::LiteralKind::IntNumber`, `Radix::ALL`, decoded numeric value, suffix, and literal token range.
- All candidates share `GroupLabel("Convert integer base")` and `refactor_rewrite("convert_integer_literal")`.

## Control Flow
The assist requires an empty selection, finds an integer literal, reads its current radix, parsed value, and optional suffix, then iterates over all other radices. It formats a replacement literal with the target prefix/base (`0b`, `0o`, decimal, or `0x` uppercase hex), appends the suffix if present, and registers one grouped assist per target radix.

## Dependencies
The file depends only on syntax literal token APIs and local assist infrastructure. No semantic type analysis is needed.

## Integration Points
The assist edits the literal token range in the current file and is grouped so the UI can show all base-conversion options together.

## Risks
Formatting is normalized: underscores and original hex letter casing are not preserved in the replacement. Parsed-value conversion means invalid or overflowing literals are not offered. Because it preserves suffix text exactly, suffix validity remains the parser's responsibility.

## Test/Build Signals
Tests cover target ranges for every radix, conversion labels and results across radices, suffix preservation, underscore-containing input normalization, non-integer literals, and non-empty selection rejection.
