# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/syntax_highlighting/tags.rs

## Purpose

This file defines the semantic highlighting vocabulary: tags, modifiers, punctuation/operator subtypes, formatting, and bitset operations.

## Important APIs/data structures

- `Highlight` combines one `HlTag` with zero or more `HlMods`.
- `HlTag` identifies the base class, including symbols, literals, comments, keywords, operators, punctuation, strings, and unresolved references.
- `HlMod` is a bit-positioned modifier enum for async, declaration, unsafe, library, documentation, injected, mutable, public, and related states.
- `HlPunct` and `HlOperator` specialize punctuation and operator classes.
- `HlMods` stores modifiers in a `u32` mask and provides `contains`, `is_empty`, and `iter`.

## Control flow

Display conversion maps each tag and modifier to the stable snake-case strings used by HTML CSS classes and semantic-token protocol conversion. `Highlight::to_string()` prints the tag followed by dot-separated modifiers in `HlMod::ALL` order. `BitOr` and `BitOrAssign` implementations let callers build highlights fluently, such as `HlTag::Keyword | HlMod::ControlFlow`.

## Dependencies

The file depends on `ide_db::SymbolKind` for symbol tags, standard formatting traits, and bit operations. It does not depend on HIR or syntax directly.

## Integration points

All syntax-highlighting modules produce or consume these types. The parent feature documentation must stay synchronized with this vocabulary, and downstream protocol conversion uses the same string concepts. `html.rs` depends on `Display` output for CSS class names.

## Risks

`HlMod` uses `repr(u8)` and a `u32` mask; adding more than 32 modifiers would break the bitset assumption. The comment warns that adding/changing tags requires updating feature docs and protocol string mappings. `HlMod::ALL` order controls display order and must include every modifier through `Unsafe`.

## Test/build signals

There are no in-file tests. Build safety comes from enum matching in display methods and from the debug assertion in `HlMod::mask` that checks the modifier count against the bitset width.
