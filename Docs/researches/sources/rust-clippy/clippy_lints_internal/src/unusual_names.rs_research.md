# Research: sources/rust-clippy/clippy_lints_internal/src/unusual_names.rs

## Purpose

This internal lint enforces conventional variable and parameter names for common rustc/Clippy concepts, such as `cx` for lint contexts and `app` or `applicability` for `Applicability`.

## Important APIs/Data Structures

It declares `UNUSUAL_NAMES` and `UnusualNames`. `USUAL_NAMES` maps four `PathLookup` targets to a human-readable type string and accepted symbols: `Applicability`, `EarlyContext`, `LateContext`, and `TyCtxt`.

## Control Flow

`check_stmt` inspects let bindings with initializers and checks the binding name against the initializer type. `check_fn` skips closures, pairs function parameters with signature input types, and checks each parameter pattern. `check_pat_name_for_ty` peels references, matches the type against `USUAL_NAMES`, then reports identifiers that are not accepted, not `self`, and not underscore-prefixed.

## Dependencies

The module depends on Clippy diagnostics, `PathLookup`, `sym`, `itertools::Itertools` for formatting allowed names, local path constants, rustc HIR function and pattern structures, type APIs, and span symbols.

## Integration Points

`lib.rs` registers this late pass. It integrates with Clippy internal style conventions and indirectly with rustc type resolution for both local variables and function parameters.

## Risks

Only simple binding patterns are checked, so destructuring is ignored. Type aliases or wrapper types may not match intended concepts. The allowed-name list is small and style-driven, so legitimate local naming exceptions need `allow` or underscore prefixes.

## Test/Build Signals

Tests should cover parameter and local bindings for all four known types, references to those types, underscore-prefixed names, `self`, closures, and accepted names. Build validates `PathLookup::matches_ty` behavior.
