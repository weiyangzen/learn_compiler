# Research: sources/rust/compiler/rustc_interface/src/limits.rs

## Purpose
This file registers crate-level limit providers for recursion depth, move size, type length, and pattern complexity. It reads crate attributes and session options to produce `rustc_session::Limits`.

## Important APIs/Data Structures
`provide` installs the `limits` query provider. `get_recursion_limit` computes the recursion limit from `#![recursion_limit]` and the `-Zmin-recursion-limit` option. The resulting `Limits` contains `recursion_limit`, `move_size_limit`, `type_length_limit`, and `pattern_complexity_limit`.

## Control Flow
The provider reads crate HIR attributes, uses `find_attr!` to locate limit attributes, and supplies defaults when attributes are absent. Recursion limit defaults to `128` but is raised to the unstable minimum when configured. Move size defaults from unstable options or zero, type length defaults to `2^24`, and pattern complexity defaults to unlimited.

## Dependencies
The file depends on HIR limit and attribute utilities, query `Providers`, and `Session`/`Limits` from `rustc_session`.

## Integration Points
`rustc_interface` query provider setup calls `provide`, making limits available through `tcx.limits`. The recursion limit helper is separate because macro expansion needs it early.

## Risks
Defaults affect compiler behavior and diagnostics for deeply recursive macros/types/patterns. Reading recursion limit before macro expansion means this path must not depend on later compiler state. Changes can shift UI test outputs for recursion or type-length errors.

## Test/Build Signals
Signals include UI tests for `recursion_limit`, `move_size_limit`, `type_length_limit`, and pattern complexity limit attributes, plus tests using `-Zmin-recursion-limit`.
