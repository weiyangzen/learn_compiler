# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/match_wild_err_arm.rs

## Purpose
Detects `Err(_)` catch-all match arms that take drastic actions such as panicking, encouraging more specific error handling.

## Important APIs/Data Structures
Exports `check`, using helper logic to identify result error wildcard patterns and panic-like arm bodies.

## Control Flow
The checker scans match arms, recognizes `Err(_)` patterns against `Result`, inspects the body for panic/abort-style macros or drastic control flow, and emits `MATCH_WILD_ERR_ARM` on the broad error arm.

## Dependencies
Uses `clippy_utils` diagnostics and macro helpers, HIR arm/pattern/expression structures, type resolution for `Result::Err`, and the lint constant from `mod.rs`.

## Integration Points
Called from the match dispatcher for non-expansion matches before cfg-sensitive arm comparison lints. It is pedantic and intentionally limited to match arms rather than all result handling.

## Risks
Macro detection is heuristic; user-defined panic wrappers or non-panicking drastic actions may be missed. Overeager matching could complain about deliberate top-level error boundaries.

## Test/Build Signals
UI tests need `panic!`, `unimplemented!`, `todo!`, non-panicking error arms, named error bindings, and matches over non-Result enums with `Err`-like names.
