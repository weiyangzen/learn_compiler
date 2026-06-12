# Research: sources/rust-clippy/clippy_lints/src/transmute/useless_transmute.rs

## Purpose
Implements `USELESS_TRANSMUTE`, catching transmutes that preserve type identity or only convert a reference to a pointer.

## Important APIs/Data Structures
`check` takes source/target types and the argument expression; it uses suggestion helpers when a reference-to-pointer replacement is possible.

## Control Flow
It lints exact same-type transmutes without erased regions, handles reference-to-raw-pointer cases with optional cast suggestions, treats integer-to-pointer transmutes as already covered by rustc, and ignores other shapes.

## Dependencies
Uses rustc type kind matching, `TypeVisitableExt` for erased region checks, `clippy_utils::sugg`, and diagnostic helpers.

## Integration Points
Runs inside the transmute lint group and returns `true` for both Clippy diagnostics and rustc-owned integer-pointer cases so the parent can stop further checks.

## Risks
Reference-to-pointer suggestions are deliberately `Unspecified` because coercions and lifetimes can make fully automatic rewrites invalid.

## Test/Build Signals
UI tests should cover identical types, erased-region cases, `&T` to `*const/*mut T`, cast chains through different pointee mutability, and integer-to-pointer deferral.
