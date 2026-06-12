# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/tests/macros.rs

## Purpose
This file tests hir-ty inference through macro-expanded Rust code. It covers `macro_rules!`, macro 2.0 `macro`, legacy textual scope, path-qualified and re-exported macros, macro-generated impls and associated items, `$crate` hygiene, built-in macros, derive expansion, cfg-controlled macro output, unexpandable attribute proc macros, inline assembly, and macro use in expression, type, item, and pattern-related positions.

## Important APIs/Data Structures
- `check_infer` validates full expression inference snapshots.
- `check_types` validates selected inline type annotations.
- `check_infer_with_mismatches` validates inference plus expected mismatch diagnostics.
- `check_no_mismatches` asserts successful typing without mismatch reports.
- `expect!` stores snapshot output for macro-expanded expression ranges, including `!`-prefixed synthetic ranges.
- `bench`, `bench_fixture`, and `skip_slow_tests` support the include-macro benchmark.

## Control Flow
The tests feed multi-file fixtures into the shared harness. Macro expansion is performed by the upstream test database before hir-ty inference inspects bodies and items. Early tests confirm expression macros expand in many expression contexts. Middle tests focus on generated impls, assoc items, `$crate` paths, local inner macros, built-in macros such as `line!`, `file!`, `column!`, `concat!`, `include!`, `include_str!`, `env!`, and `option_env!`, and derives. Later tests cover macro output in type aliases and type positions, recursive macro failure, cfg tails, unexpandable proc-macro attributes, derives with bounds, and `asm!` typing.

## Dependencies
- Depends on `expect_test`, `test_utils`, and sibling hir-ty helpers.
- Relies on macro expansion, hygiene, def-site vs call-site resolution, fixture file loading, builtin macro emulation, minicore fixtures, derive expansion, cfg evaluation, and body/type lowering of expanded syntax.
- Cross-crate fixtures model exported macros and `$crate` references without requiring the full standard library.

## Integration Points
This module sits at the boundary between the macro expansion system and hir-ty. It verifies that expanded items enter def maps and impl collections, expanded expressions receive usable type IDs and source ranges, generated associated items participate in method resolution, and built-in macros that load files or strings produce the expected semantic artifacts. It also protects editor behavior for incomplete proc-macro setups by checking inference inside unexpandable attributed items.

## Risks
- Macro source ranges and synthetic expression IDs are fragile and can change when expansion mapping changes.
- Hygiene regressions can silently bind `$crate` or local macros to the wrong crate/module.
- Recursive or unexpandable macros must fail gracefully; a regression can become a hang, a panic, or widespread `{unknown}` types.
- Built-in include behavior depends on fixture path handling and lazy nested macro expansion.
- Derive and asm tests depend on minicore feature coverage.

## Test/Build Signals
The file contains 55 `#[test]` cases, including one skipped slow benchmark path guarded by `skip_slow_tests`. Passing it signals that hir-ty can infer through the main macro expansion forms used by rust-analyzer tests and can tolerate failed or unavailable expansions.
