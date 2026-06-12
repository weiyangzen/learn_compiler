# Research: sources/rust-clippy/clippy_lints/src/utils/author.rs

## Purpose

`utils/author.rs` implements the internal `Author` utility pass. When code is annotated with `#[clippy::author]`, it prints Rust matcher code that can be used as a starting point for writing new Clippy lints.

## Important APIs and Data Structures

- `Author` is a late lint pass with no registered lint diagnostics.
- `PrintVisitor` recursively prints let-chain conditions for HIR expressions, statements, patterns, bodies, literals, paths, and higher-level constructs.
- `Binding<T>` gives stable variable names to generated code.
- `OptionPat<T>` formats optional pattern fragments.
- Helper macros `out!`, `bind!`, `opt_bind!`, `field!`, and `chain!` reduce repeated code generation logic.

## Control Flow

Late pass hooks check items, impl items, trait items, arms, expressions, and statements for the `clippy::author` attribute. `check_node()` invokes `PrintVisitor` and wraps generated conditions in a block containing a placeholder lint comment. `PrintVisitor` walks the annotated HIR node, printing chained conditions for exact node kinds, nested fields, paths, literals, and selected high-level desugarings such as while, while-let, and for loops.

## Dependencies

The utility depends on Clippy HIR helpers, built-in attribute lookup, rustc HIR node definitions, diagnostic/path resolution helpers, rustc literal and type enums, itertools, `FxHashMap`, and stdout printing.

## Integration Points

It is part of Clippy's development tooling rather than user-facing linting. It integrates with UI-test workflows that place `#[clippy::author]` in test code and inspect generated stdout for lint skeletons.

## Risks

Generated code is a starting point, not guaranteed complete or idiomatic. Unsupported HIR variants can be shallowly handled or panic, such as the explicit `unimplemented!` for unsafe binder casts. Because it prints to stdout, output format changes can affect authoring workflows and tests.

## Test and Build Signals

Tests should cover annotated expressions, statements, items, patterns, literals, external paths, closures, loops, and ignore behavior for expression statements already carrying the attribute. Build signals include HIR enum drift: every new expression or pattern variant may need author output support.
