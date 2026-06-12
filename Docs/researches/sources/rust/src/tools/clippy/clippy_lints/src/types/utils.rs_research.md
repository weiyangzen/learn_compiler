# Research: sources/rust/src/tools/clippy/clippy_lints/src/types/utils.rs

## Purpose
This utility file exposes a small helper for type lints that need to detect whether a generic argument is itself a reference type.

## Important APIs/Data Structures
The only exported helper is `pub(super) fn match_borrows_parameter(cx, qpath) -> Option<Span>`. It returns the span of the first generic type argument if it is `TyKind::Ref`.

## Control Flow
The function gets the last path segment, checks that generic arguments are not parenthesized, finds the first type generic argument, and returns its span when that argument is a reference.

## Dependencies
It uses `clippy_utils::last_path_segment`, HIR generic arguments, `GenericArgsParentheses`, `QPath`, `TyKind`, and `Span`.

## Integration Points
`redundant_allocation.rs` uses this helper to identify `Box<&T>`, `Rc<&T>`, and `Arc<&T>` style redundant allocations.

## Risks
The helper only checks the first generic type argument and ignores associated/const generics. It assumes callers have already identified a relevant outer type.

## Test/Build Signals
Tests should indirectly cover parenthesized generics, reference and non-reference first arguments, and paths with no generic arguments. Build risk is minimal.
