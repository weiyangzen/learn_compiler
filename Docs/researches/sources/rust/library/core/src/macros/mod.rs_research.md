# Research: sources/rust/library/core/src/macros/mod.rs

## Purpose

`macros/mod.rs` defines the core macro surface for assertions, formatting, panic helpers, compile-time introspection, inclusion, testing attributes, derivation attributes, and unstable compiler-facing macros. It combines ordinary `macro_rules!` wrappers, declarative `pub macro` definitions, and compiler built-ins documented at the library level.

## Important APIs and Data Structures

- Runtime assertion and panic macros include `panic!`, compiler built-in `assert!`, `assert_eq!`, `assert_ne!`, `assert_matches!`, and their debug variants.
- Predicate and error-flow helpers include `matches!` and deprecated `r#try!`.
- Formatting macros include `write!`, `writeln!`, compiler built-in `format_args!`, unstable `const_format_args!`, and internal `format_args_nl!`.
- Panic convenience macros include `unreachable!`, `unimplemented!`, and `todo!`.
- Compile-time and source-location macros include `compile_error!`, `env!`, `option_env!`, `concat_bytes!`, `concat!`, `line!`, `column!`, `file!`, `stringify!`, `include_str!`, `include_bytes!`, `module_path!`, `cfg!`, `cfg_select!`, and `include!`.
- Attribute-style built-ins include `derive`, `derive_const`, `test`, `bench`, `test_case`, `global_allocator`, contracts attributes, `alloc_error_handler`, `cfg_accessible`, `cfg_eval`, `define_opaque`, autodiff attributes, `From`, and externally implementable item helpers.
- Debugging and syntax placeholders include `log_syntax!`, `trace_macros!`, `type_ascribe!`, and `deref!`.
- The nested `pub(crate) mod builtin` groups compiler-provided macros whose expansion logic is not implemented in this file.

## Control Flow

Ordinary macros in this file expand to small Rust control-flow patterns. `assert_eq!` and `assert_ne!` borrow both operands once, compare them, and call `panicking::assert_failed` only on failure. Debug assertion macros wrap their stable counterparts in `if cfg!(debug_assertions)`. `matches!` expands to a `match` expression with an optional guard. `r#try!` matches a `Result`, returning converted errors early. `write!` and `writeln!` call `write_fmt` with `format_args!` or `format_args_nl!`.

Several macros are compiler built-ins: this file supplies names, attributes, documentation, stability metadata, and fallback syntactic shapes, while the compiler supplies expansion. Built-in panic and unreachable macros route to edition-specific behavior, and built-in assertion/formatting/location/include macros are handled during compilation.

## Dependencies

The macro definitions depend heavily on `$crate` paths into `panicking`, `panic`, `option`, `result`, `convert`, and formatting support. They also depend on compiler recognition through `#[rustc_builtin_macro]`, diagnostic items, macro export behavior, stability attributes, and internal feature allowances such as `panic_internals`, `edition_panic`, `format_args_nl`, and `fmt_internals`.

Documentation depends on `panic.md` and extensive rustdoc examples. Attribute macros depend on compiler implementations for derivation, tests, allocation handlers, contracts, autodiff, cfg evaluation, and external item implementation hooks.

## Integration Points

`lib.rs` imports this module with `#[macro_use]` and re-exports selected `pub macro` items such as `assert_matches`, `debug_assert_matches`, `derive`, and `cfg_select`. Many macros are exported globally with `#[macro_export]`, making them part of the standard macro surface used by `core`, `std`, and downstream crates.

Formatting macros integrate with `fmt::Arguments` and writer traits; assertion macros integrate with panic internals and diagnostics; include and environment macros integrate with the compiler's source-file and environment tracking; test and bench attributes integrate with the test harness; derivation and contracts macros integrate with compiler expansion phases.

## Risks

Macro hygiene and evaluation count are major risks. Assertion macros intentionally borrow operands once and defer formatting until failure; changing this can introduce side effects, borrow checker regressions, or performance changes. Built-in macro declarations must stay aligned with compiler expansion logic and stability metadata. Edition-sensitive `panic!` and `unreachable!` behavior must remain correct for callers from different editions.

Include and environment macros affect reproducibility and path handling. Debug assertion macros must remain type-checked even when disabled. Attribute built-ins are compiler contracts, so signature or visibility changes can break bootstrap, rustdoc, or feature-gated tests.

## Test and Build Signals

Signals include successful `core` bootstrap, macro expansion tests, UI diagnostics for malformed macro inputs, rustdoc examples and compile-fail examples, assertion panic message tests, `debug_assertions` on/off behavior, formatting macro tests, include/env path tracking tests, edition-specific panic behavior, and feature-gated tests for unstable built-ins such as autodiff, contracts, cfg evaluation, and derive variants.
