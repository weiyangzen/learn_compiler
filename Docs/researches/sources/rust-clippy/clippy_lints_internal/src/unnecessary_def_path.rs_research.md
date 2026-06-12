# Research: sources/rust-clippy/clippy_lints_internal/src/unnecessary_def_path.rs

## Purpose

This internal lint warns when a `PathLookup` def path is used for an item that already has a diagnostic item or language item. The goal is to prefer stable and cheaper rustc item identifiers over path lookup constants.

## Important APIs/Data Structures

It declares `UNNECESSARY_DEF_PATH` and `UnnecessaryDefPath`. `get_lang_item_name` scans `tcx.lang_items()` for a matching `DefId`. The pass reconstructs a symbol path from `PathLookup::new` macro output and resolves it with `lookup_path`.

## Control Flow

`check_expr` matches calls to `PathLookup::new`, peels reference operators from the path array, and determines namespace from the outer macro name (`type_path`, `value_path`, or `macro_path`). It constant-evaluates each path segment to a `Symbol`, looks up matching definitions, then reports if rustc exposes a diagnostic name or lang item for that definition.

## Dependencies

The module depends on local path lookup for `PATH_LOOKUP_NEW`, Clippy diagnostics, `clippy_utils::paths::{lookup_path, PathNS}`, `peel_ref_operators`, `MaybeQPath`, rustc HIR, MIR constant values, and symbols.

## Integration Points

`lib.rs` registers the late pass. It directly audits `internal_paths.rs` and similar Clippy path tables that use the `type_path!`, `value_path!`, and `macro_path!` macros.

## Risks

The lint assumes `PathLookup::new` calls originate from known path macros; unknown macro names are unreachable. Segment reconstruction panics if the path array cannot be constant-evaluated. Some def paths may still be useful for uniform internal lint checking, requiring explicit expectations.

## Test/Build Signals

Tests should cover diagnostic item hits, lang item hits, and paths without alternatives. Build failures will reveal rustc API changes in `lookup_path`, constant evaluation, or lang item iteration.
