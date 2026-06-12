# Research: sources/rust/src/tools/unicode-table-generator/src/fmt_helpers.rs

Purpose

This small helper module centralizes formatting wrappers used when emitting generated Unicode tables. It makes numeric constants and escaped characters stable and readable in generated Rust source.

Important APIs/Data Structures

- `Hex<T>(pub T)` formats any `LowerHex` value as zero-padded lowercase hexadecimal with width based on the type size.
- `CharEscape(pub char)` formats a character using `escape_default` inside Rust character quotes.
- Both wrappers implement `Debug` and `Display` consistently.

Control Flow

Formatting is invoked by standard formatter calls. `Hex` computes the nibble width as twice `size_of::<T>()`; `CharEscape` delegates to `char::escape_default`. There is no mutable state.

Dependencies

Only `std::fmt` and `std::mem::size_of` are used. Other generator modules depend on this one for stable table output.

Integration Points

`case_mapping.rs` uses `Hex<u16>` for generated LUT contents and descriptions. `main.rs` uses `CharEscape` for generated test ranges and case mapping test data.

Risks

The formatting width is type-size based, so changing the wrapped integer type changes emitted literal width. `CharEscape` is designed for Rust source output; using it in non-Rust contexts would include Rust-style quoting.

Test/Build Signals

Successful generator compilation verifies the wrapper trait implementations. Generated diffs in Unicode data files are the main signal that formatting remains stable.
