# Research: sources/rust/library/std/src/ascii.rs

## Purpose
This module provides ASCII-specific string and character operations in `std`, mostly as re-exports and deprecated compatibility trait implementations.

## Important APIs/Data Structures
It re-exports unstable `core::ascii::Char` and stable `EscapeDefault`/`escape_default`. The deprecated `AsciiExt` trait defines associated type `Owned` and methods for ASCII detection, case conversion, case-insensitive equality, and in-place case mutation. Implementations exist for `u8`, `char`, `[u8]`, and `str`.

## Control Flow
The `delegating_ascii_methods!` macro implements every trait method by forwarding to the corresponding inherent method on the receiver type. There is no independent ASCII algorithm in this file.

## Dependencies
It depends on `core::ascii` and inherent ASCII methods on primitive/string/slice types. The `[u8]` and `str` implementations use `Vec<u8>` and `String` as owned outputs.

## Integration Points
This preserves old `std::ascii::AsciiExt` compatibility while directing users to inherent methods. `escape_default` remains the stable iterator API for escaping characters.

## Risks
The trait is deprecated but stable, so it must remain source-compatible. Forwarding method names are identical to trait names, so resolution must continue to target inherent methods rather than recurse.

## Test/Build Signals
Rustdoc examples and standard library compatibility tests validate behavior. Deprecation warnings are expected for direct `AsciiExt` use.
