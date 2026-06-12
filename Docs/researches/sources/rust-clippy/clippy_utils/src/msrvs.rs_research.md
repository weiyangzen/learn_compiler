# Research: sources/rust-clippy/clippy_utils/src/msrvs.rs

## Purpose
`msrvs.rs` centralizes Clippy's minimum-supported-Rust-version constants and tracking logic. It lets lints compare feature or library-item stabilization versions against the configured MSRV from `clippy.toml`, `Cargo.toml`, or scoped `#[clippy::msrv = "..."]` attributes.

## Important APIs/data structures
The `msrv_aliases!` macro defines many public `RustcVersion` constants such as `LET_CHAINS`, `LET_ELSE`, `FORMAT_ARGS_CAPTURE`, and `QUESTION_MARK_OPERATOR`. `SEEN_MSRV_ATTR` is a global `AtomicBool` used to avoid late-pass parent traversal when no `clippy::msrv` attribute was seen early. `Msrv(Option<RustcVersion>)` is the late-pass tracker and implements `Deserialize`. `MsrvStack` tracks nested MSRV attributes for early passes. `parse_attrs` validates and diagnoses `#[clippy::msrv]` attributes.

## Control flow
Configuration deserialization parses a version string into `RustcVersion`. `Msrv::read_cargo` reads `CARGO_PKG_RUST_VERSION`; if no Clippy MSRV is configured, it adopts the Cargo value, otherwise it warns on mismatch. In late passes, `Msrv::current(cx)` checks `SEEN_MSRV_ATTR`; if any scoped MSRV attribute was seen, it walks from `cx.last_node_with_lint_attrs` through HIR parents and returns the nearest parsed attribute, otherwise it returns the configured value. `Msrv::meets` treats an unspecified MSRV as allowing all features. In early passes, `MsrvStack::check_attributes` pushes parsed attributes and sets the global flag, while `check_attributes_post` pops after leaving the attributed node.

## Dependencies
The module depends on Clippy `sym`, rustc AST attributes and `AttributeExt`, `rustc_attr_parsing::parse_version`, HIR `RustcVersion`, `LateContext`, `Session`, `Symbol`, serde deserialization, `SmallVec`, and atomic operations.

## Integration points
Individual lints import version constants and call `msrv.meets(cx, REQUIRED)` or `MsrvStack::meets(REQUIRED)` before emitting suggestions that require newer Rust. `lib.rs` provides `extract_msrv_attr!`, which wires early lint passes to `MsrvStack::check_attributes` and `check_attributes_post`. `can_use_if_let_chains` combines this module's `LET_CHAINS` constant with edition checks.

## Risks
The version constant table must be kept current with Rust stabilization history; stale aliases cause incorrect lint gating. The global `SEEN_MSRV_ATTR` is an optimization with cross-pass state, so tests and driver reuse must account for it. Scoped attribute handling depends on `last_node_with_lint_attrs` and HIR parent traversal, which can be expensive if attributes are common. Duplicate or malformed attributes are diagnosed but ignored for current-version purposes.

## Test/build signals
Useful tests cover TOML MSRV deserialization, Cargo `rust-version` fallback and mismatch warning, scoped `#[clippy::msrv]` overrides, duplicate and malformed attributes, unspecified MSRV behavior, and representative lints gated by constants such as `LET_ELSE` and `LET_CHAINS`. Build failures are likely when rustc changes `RustcVersion`, attribute parsing APIs, or lint context fields.
