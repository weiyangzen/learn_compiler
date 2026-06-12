# Research: sources/rust-clippy/clippy_lints/src/types/mod.rs

## Purpose
Defines the aggregate `Types` lint pass and declares the type-oriented lints for borrowed boxes, boxed collections, linked lists, nested options, owned Cows, shared buffers, redundant allocation, type complexity, and `Vec<Box<T>>`.

## Important APIs/Data Structures
`Types` stores thresholds and API-breaking policy; `CheckTyContext` carries trait/body/export/nesting state. Key methods are `new`, `check_fn_decl`, `check_ty`, and `is_type_change_allowed`.

## Control Flow
Late pass hooks visit function signatures, items, impl items, fields, trait items, and local annotations. `check_ty` skips expansions and trait impls, runs type-complexity at top level, dispatches path lints under API-safety gating, and recursively descends generic arguments, references, slices, arrays, pointers, and tuples.

## Dependencies
Depends on `clippy_config::Conf`, HIR type structures, visibility tracking, rustc lint pass traits, and all sibling modules under `types/`.

## Integration Points
This is the entry point that registers all `types` lints via `impl_lint_pass!` and coordinates per-file checks.

## Risks
Traversal order stops after the first triggered lint for a type, so diagnostics can mask lower-priority nested issues. API gating and trait-impl skips avoid breakage but can hide real smells.

## Test/Build Signals
Build signal is successful registration of all declared lints. Tests should cover every hook: functions, closures, fields, constants, trait items, impl constants, local type annotations, nesting, exported API gating, and macro expansion skips.
