# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/repr.rs

## Purpose
Parses `#[repr(...)]` hints and internal `#[rustc_align(...)]`/`#[rustc_align_static(...)]` alignment attributes.

## Important APIs/data structures
`ReprParser` combines `(ReprAttr, Span)` items into `AttributeKind::Repr`. Helpers map integer words to `IntType`, parse `align`/`packed` arguments, and validate power-of-two alignments. `RustcAlignParser` and `RustcAlignStaticParser` select the maximum parsed alignment.

## Control flow
`ReprParser::extend` requires a non-empty list, rejects literals, and parses each meta item through `parse_repr`. `parse_repr` distinguishes no-arg hints (`C`, `Rust`, `simd`, `transparent`, integer types), `packed` optional alignment, and `align` required alignment, emitting specific diagnostics for wrong forms. `parse_alignment` requires an unsuffixed integer, power of two, representable `Align`, and <= target `isize::MAX`.

## Dependencies
Uses `rustc_abi::{Align, Size}`, AST literal kinds, HIR repr types, target pointer width, and repr diagnostics.

## Integration points
Type layout, ABI, and representation checking consume the combined repr list. Target legality for some reprs is still checked in later passes.

## Risks
Allowed targets are broad because argument-dependent validation remains elsewhere. Alignment constraints depend on target pointer width and `Align::from_bytes` behavior.

## Test/build signals
Cover all repr hints, empty list warning, literals, invalid list/name-value shapes, alignment edge cases, target-width bounds, duplicate/multiple repr attributes, and rustc-align max-selection behavior.
