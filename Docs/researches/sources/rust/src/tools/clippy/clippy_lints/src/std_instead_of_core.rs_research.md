# Research: sources/rust/src/tools/clippy/clippy_lints/src/std_instead_of_core.rs

## Purpose

Implements three restriction lints: `ALLOC_INSTEAD_OF_CORE`, `STD_INSTEAD_OF_ALLOC`, and `STD_INSTEAD_OF_CORE`, encouraging imports from the smallest available standard crate.

## Important APIs/Data Structures

`StdReexports` stores pending lint points for one crate-root path span and the configured MSRV. `LintPoint` records either an available replacement or a conflict. Helpers include `emit_lints`, `get_first_segment`, and `is_stable`.

## Control Flow

`check_path` examines resolved paths whose first named segment is `std` or `alloc`, skips macros and unstable items, and compares the defining crate of the resolved item. It batches same-root paths so a whole first segment can be machine-replaced when all points agree, otherwise it emits help on each last segment. Post hooks flush pending points at block, body, and crate boundaries.

## Dependencies

Depends on rustc path resolution, crate names, stability metadata, MSRV checks, source-map macro filtering, and Clippy proc-macro utilities. Diagnostics use both replacement suggestions and help-only fallbacks.

## Integration Points

The pass integrates with Clippy configuration through `Conf::msrv` and late path checking. It is important for no-std migration workflows and interacts with standard library diagnostic/stability metadata.

## Risks

Partial MSRV awareness means some moved items may be missed or conservatively skipped. Batching must handle conflicts when one `std` path resolves to `core` and another to `alloc`; otherwise a root replacement could be wrong.

## Test/Build Signals

Tests should cover `std` to `core`, `std` to `alloc`, `alloc` to `core`, grouped replacements, conflicting segments, global paths, macro/proc-macro suppression, unstable or MSRV-gated items, and path flushing across blocks and bodies.
