# Research: sources/rust/compiler/rustc_lint/Cargo.toml

## Purpose

This manifest defines the `rustc_lint` compiler crate, which hosts lint pass implementations, lint context utilities, diagnostics, and integration with HIR/type checking. It declares rustc-internal dependencies needed by lint passes plus a few external utility crates.

## Important APIs/Data Structures

- Package name is `rustc_lint`, version `0.0.0`, edition `2024`.
- Dependencies include core compiler crates such as `rustc_ast`, `rustc_hir`, `rustc_middle`, `rustc_session`, `rustc_errors`, `rustc_trait_selection`, `rustc_span`, and `rustc_target`.
- External dependencies include `bitflags`, `rustc_apfloat`, `smallvec`, `tracing`, and `unicode-security`.
- The dependency block is protected by tidy alphabetical comments.

## Control Flow

Cargo/bootstrap uses this manifest to compile the lint crate and its modules. The manifest does not define custom build steps; its practical control effect is dependency availability and edition selection. The tidy alphabetical markers imply automated or review-enforced ordering expectations.

## Dependencies

The listed rustc crates provide AST/HIR traversal, type information, diagnostics, session lint declarations, target details, trait suggestion helpers, parsing support, and macro-derived diagnostics. `smallvec` and `bitflags` support compact internal data structures, `tracing` supports instrumentation, and `unicode-security` supports identifier/security lints.

## Integration Points

`rustc_lint` is consumed by `rustc_interface::passes` for early and late lint checks, and its individual modules provide lint passes declared and registered elsewhere in the crate. The manifest's inclusion of `rustc_trait_selection` is specifically relevant to async-trait lint suggestions in the listed source files.

## Risks

- Adding dependencies outside tidy order can fail repository tidy checks.
- Removing a dependency can break modules that are conditionally less obvious from a single file.
- Because this is a compiler-internal crate, dependency version and path changes can affect bootstrap layering.

## Test/Build Signals

Build signals are `x check compiler/rustc_lint` and full compiler builds. Behavioral signals come from lint UI tests under `tests/ui/lint` and specific lint modules' diagnostics when dependency or feature availability changes.
