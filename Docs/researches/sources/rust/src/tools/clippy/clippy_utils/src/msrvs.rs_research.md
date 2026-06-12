# Research: sources/rust/src/tools/clippy/clippy_utils/src/msrvs.rs

## Purpose

`msrvs.rs` centralizes Clippy's minimum-supported-Rust-version constants and tracking logic. It lets lints compare feature or library-item stabilization versions against the configured MSRV from `clippy.toml`, `Cargo.toml`, or scoped `#[clippy::msrv = "..."]` attributes.

## Important APIs/data structures

- `msrv_aliases!` defines public `RustcVersion` constants for stabilized features and library items, such as `LET_CHAINS`, `LET_ELSE`, `FORMAT_ARGS_CAPTURE`, and `QUESTION_MARK_OPERATOR`.
- `SEEN_MSRV_ATTR` is a global `AtomicBool` used to avoid late-pass parent traversal when no scoped MSRV attribute was seen early.
- `Msrv(Option<RustcVersion>)` is the late-pass tracker and implements `Deserialize`.
- `MsrvStack` tracks nested MSRV attributes in early passes with a `SmallVec`.
- `parse_attrs` validates `#[clippy::msrv]` attributes, reports duplicates or malformed values, and returns parsed `RustcVersion`s.

## Control flow

Deserialization parses a configured version string with `parse_version`. `Msrv::read_cargo` reads `CARGO_PKG_RUST_VERSION`; if no Clippy MSRV is configured, it adopts the Cargo value, otherwise it warns when the two values differ. In late lint passes, `Msrv::current(cx)` first checks `SEEN_MSRV_ATTR`; if any scoped attribute was observed, it walks from `cx.last_node_with_lint_attrs` through HIR parents and returns the nearest parsed attribute. If no scoped attribute applies, it returns the configured value. `Msrv::meets` treats an unspecified MSRV as allowing all features.

In early passes, `MsrvStack::check_attributes` parses attributes, sets the global seen flag, and pushes a scoped version. `check_attributes_post` pops after leaving a node with a parsed MSRV attribute. `MsrvStack::meets` checks the current top of the stack with the same unspecified-allows behavior.

## Dependencies

The module depends on Clippy `sym`, rustc AST attributes and `AttributeExt`, `rustc_attr_parsing::parse_version`, HIR `RustcVersion`, `LateContext`, `Session`, `Symbol`, serde deserialization, `SmallVec`, and atomic operations.

## Integration points

Individual lints import version constants and call `msrv.meets(cx, REQUIRED)` or `MsrvStack::meets(REQUIRED)` before emitting suggestions that require newer Rust. `lib.rs` provides `extract_msrv_attr!`, which wires early lint passes into `MsrvStack::check_attributes` and `check_attributes_post`. `can_use_if_let_chains` combines this module's `LET_CHAINS` constant with Rust edition checks.

## Risks

The version constant table must stay current with Rust stabilization history; stale aliases cause incorrect lint gating. `SEEN_MSRV_ATTR` is global cross-pass state and can affect driver reuse or tests if not considered. Scoped late-pass lookup depends on `last_node_with_lint_attrs` and HIR parent traversal, which can be expensive if scoped attributes are common. Duplicate or malformed attributes are diagnosed but do not produce a current version.

## Test/build signals

Useful tests cover TOML MSRV deserialization, Cargo `rust-version` fallback, Cargo/TOML mismatch warnings, scoped `#[clippy::msrv]` overrides, duplicate and malformed attributes, unspecified MSRV behavior, and representative lints gated by constants such as `LET_ELSE` and `LET_CHAINS`. Build failures are likely when rustc changes `RustcVersion`, attribute parsing APIs, lint context fields, or session diagnostics.
