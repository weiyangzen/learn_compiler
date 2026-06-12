# Research: sources/rust-clippy/clippy_lints_internal/src/msrv_attr_impl.rs

## Purpose

This internal lint checks that an `EarlyLintPass` implementation for a lint pass containing an `MsrvStack` field also implements attribute extraction via `extract_msrv_attr!()`.

## Important APIs/Data Structures

The file declares `MISSING_MSRV_ATTR_IMPL` and `MsrvAttrImpl`. It uses `internal_paths::EARLY_LINT_PASS` to identify trait impls and `internal_paths::MSRV_STACK` to detect fields whose type walk contains `MsrvStack`.

## Control Flow

`check_item` matches trait implementations, resolves their trait reference, and filters to `EarlyLintPass`. It then inspects the self type, requires it to be a struct, scans all fields for a type containing `MsrvStack`, and checks whether any impl item is named `check_attributes`. If not, it emits a machine-applicable insertion right after the opening brace of the impl.

## Dependencies

The module depends on Clippy diagnostic and source snippet helpers, local path lookups, rustc HIR item forms, lint context access, type walking through `GenericArgKind`, and rustc session lint declarations.

## Integration Points

`lib.rs` registers the pass as a late lint. It integrates with Clippy's MSRV infrastructure by enforcing a convention around `MsrvStack` fields and the `extract_msrv_attr!` macro-generated `check_attributes` method.

## Risks

The detection is convention based: a manual `check_attributes` implementation satisfies it, while future macro changes or renamed methods would require updates. The type walk must keep matching `MsrvStack` through wrappers and generic arguments. The suggestion assumes a normal impl block brace span.

## Test/Build Signals

UI tests should include an `EarlyLintPass` struct with and without `MsrvStack`, with and without `extract_msrv_attr!`, and ensure the suggested insertion compiles. A normal crate build validates rustc type API usage.
