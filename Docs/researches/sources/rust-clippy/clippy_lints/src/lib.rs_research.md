# Research: sources/rust-clippy/clippy_lints/src/lib.rs

## Purpose
`lib.rs` is the crate root for `clippy_lints`. It enables rustc-private features, imports compiler crates and Clippy macros, declares lint modules, exposes declared/deprecated lint metadata, implements `explain`, and registers all lint passes with rustc's `LintStore`.

## Important APIs/data structures
The central APIs are `explain(name: &str) -> i32` and `register_lint_passes(store, conf)`. Registration uses arrays of boxed constructors for pre-expansion, early, and late lint passes. Shared storages such as `FormatArgsStorage` and `AttrStorage` are cloned into passes that need cross-phase data.

## Control flow
The module declaration section lists every lint module, including all files in this work item. `explain` normalizes a requested lint name, looks it up in `declared_lints::LINTS`, prints sanitized explanation text plus configuration metadata, and returns success or failure. `register_lint_passes` first registers renamed and removed lints, then registers the pre-expansion attribute pass, builds early pass constructors, extends `store.early_passes`, builds late pass constructors parameterized by `TyCtxt`, and extends `store.late_passes`.

## Dependencies
`lib.rs` depends on many rustc crates through `extern crate`, Clippy configuration metadata, declared/deprecated lint registries, utility modules, and every lint module constructor. It also depends on `declare_clippy_lint` macros and rustc lint traits.

## Integration points
This file is the integration point for the listed lint files. Among this subset, `IntPlusOne`, `InlineTraitBounds`, `UnderscoreTyped`, and `LargeIncludeFile` are early passes; `LargeIncludeFile` is also a late pass; all other listed lint modules are registered as late passes. `IncompatibleMsrv` receives `TyCtxt` and `Conf`; many configurable lints receive `Conf`.

## Risks
Registration order can matter when passes share state or when diagnostics overlap. Missing a module declaration or registration silently prevents a lint from running. The comment markers around module and pass lists are used by Clippy tooling, so edits must preserve them.

## Test/build signals
Build signals include successful compilation of all declared modules and constructor signatures. Runtime/UI signals include lint availability through `declared_lints`, `cargo clippy --explain`, renamed/removed lint handling, and the expected early/late execution phase for each registered lint.
