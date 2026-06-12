# Research: sources/rust/src/tools/clippy/clippy_lints/src/module_style.rs

## Purpose
Implements module layout restriction lints: `INLINE_MODULES`, `MOD_MODULE_FILES`, and `SELF_NAMED_MODULE_FILES`.

## Important APIs/Data Structures
`ModStyle` tracks the working directory plus stacks for regular and inline modules. `ModState` stores source file, module identifier, path relative to the working directory, whether the module contains external child modules, path attributes, and cfg-test state.

## Control Flow
`check_crate` records the source-map working directory. `check_item` pushes module state, lints inline non-test modules when allowed, and records regular child modules. `check_item_post` pops state and runs file-layout checks for non-`#[path]` regular modules. Helpers produce move-location advice for self-named versus `mod.rs` styles and inline modules.

## Dependencies
Uses rustc AST module loading data, source-map file names, `#[cfg(test)]` detection, lint-level checks, filesystem path manipulation, and diagnostics.

## Integration Points
Registered through `impl_lint_pass!` as an early lint pass because module file layout is AST/source-map oriented.

## Risks
Path handling is sensitive to working directory, non-local source files, `#[path]`, integration test conventions, and macro-expanded inline modules. It intentionally skips inline test modules.

## Test/Build Signals
Tests should cover `mod.rs` layouts, self-named files, inline modules, nested inline modules, `#[cfg(test)]`, integration tests under `tests`, `#[path]` modules, macro expansions, and projects with all three lints allowed.
