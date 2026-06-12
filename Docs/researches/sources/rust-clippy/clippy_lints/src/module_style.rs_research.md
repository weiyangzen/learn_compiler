# Research: sources/rust-clippy/clippy_lints/src/module_style.rs

## Purpose
Implements three restriction lints governing module layout: `INLINE_MODULES`, `MOD_MODULE_FILES`, and `SELF_NAMED_MODULE_FILES`. They enforce consistent use or avoidance of inline modules and `mod.rs` versus self-named module files.

## Important APIs/Data Structures
`ModStyle` stores the working directory and two stacks: `regular_mod_stack` for loaded external modules and `inline_mod_stack` for inline modules. `ModState` records source file, module ident, path relative to the working directory, external-child presence, `#[path]`, and `cfg(test)` status.

## Control Flow
`check_crate` captures the compiler working directory. `check_item` recognizes loaded modules, builds a `ModState`, and either checks inline modules immediately or pushes external modules while tracking whether parents contain external children. `check_item_post` pops stacks and checks finished external modules for self-named or `mod.rs` style violations. Helper functions construct help messages with target move paths.

## Dependencies
The lint depends on rustc AST module loading metadata, source map file names, lint-level checks, `cfg(test)` detection, path manipulation, and span snippets.

## Integration Points
Registered by `impl_lint_pass!(ModStyle => [...])`. It runs as an early lint because module file layout is represented in AST/source metadata before HIR/type checking.

## Risks
The lint is path-sensitive and skips non-local files, `#[path]` parents, and inline test modules. Integration-test `mod.rs` usage is specially exempted. File-system conventions and source-map path normalization are the main fragility points.

## Test/Build Signals
Tests should cover inline modules, nested inline modules, `cfg(test)` modules, `#[path]`, `mod.rs` style, self-named style, integration tests, non-local files, and combinations where only one of the three lints is enabled.
