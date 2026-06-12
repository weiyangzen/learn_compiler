# Research: sources/rust/compiler/rustc_expand/Cargo.toml

## Purpose
This manifest defines the `rustc_expand` crate package, library settings, and direct dependencies. It positions macro expansion as an internal compiler crate built with Rust 2024 edition and no build script.

## Important APIs and data structures
The manifest sets package `name = "rustc_expand"`, `version = "0.0.0"`, `edition = "2024"`, and `build = false`. The `[lib]` section disables doctests. Dependencies are mostly path dependencies to sibling compiler crates, plus external crates `scoped-tls`, `smallvec` with `union` and `may_dangle` features, `thin-vec`, and `tracing`.

## Control flow
Cargo reads this file to construct the crate graph. The tidy alphabetical markers bound the dependency list for repository tooling. The comment on `rustc_proc_macro` clarifies that expansion must use the proc-macro crate version that compiled proc macros target, not the one from the compiler's own sysroot.

## Dependencies
Local dependencies include AST, AST passes, pretty-printing, attribute parsing, data structures, errors, features, HIR, lexer, lint definitions, macros, middle, parse, proc macro, serialization, session, and span crates. These dependencies show that expansion bridges parsing/AST, diagnostics, feature gates, proc-macro plumbing, and later compiler representations.

## Integration points
This manifest integrates `rustc_expand` into the compiler workspace and exposes its source modules as a library crate. The `rustc_errors` dependency is the direct connection to the diagnostic subsystem researched in the other files in this work item.

## Risks
Dependency ordering is subject to tidy checks. Changing `rustc_proc_macro` incorrectly could desynchronize proc-macro ABI expectations. Disabling doctests is intentional for compiler internals; enabling them could create unsupported test obligations. Feature flags on `smallvec` are part of the crate's expected unsafe/layout behavior and should not be changed casually.

## Test/build signals
Cargo/check builds validate the manifest and crate graph. Tidy validates alphabetical ordering between the markers. There are no manifest-local tests, but any dependency change is exercised by building `rustc_expand` and downstream compiler crates.
