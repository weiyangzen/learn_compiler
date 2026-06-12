# Research: sources/rust/compiler/rustc_middle/src/ty/pattern.rs

## Purpose

`pattern.rs` defines the interned type-level pattern wrapper used by `TyKind::Pat` and related type-system operations. It supplies cached flag computation, dereferencing, debug printing, and IR printing for range, or-pattern, and non-null patterns.

## Important APIs and Data Structures

- `PatternKind<'tcx>` aliases `rustc_type_ir::PatternKind<TyCtxt<'tcx>>`.
- `Pattern<'tcx>` wraps an interned `PatternKind` and is pass-by-value.
- The `Flags` impl computes `TypeFlags` and outer binder depth for patterns.
- `Deref` exposes the underlying `PatternKind`.
- `IrPrint<PatternKind<'tcx>> for TyCtxt<'tcx>` formats range, `!null`, and or-pattern forms.
- `IntoKind` converts `Pattern` back to its value kind.

## Control Flow

Flag computation matches the pattern kind. Ranges combine flags and binder depths from their start and end consts. Or-patterns fold flags and maximum binder depth across their contained patterns. `NotNull` carries no type flags and uses the innermost binder.

Printing emits `start..=end` for ranges, but shortens ranges that end at the scalar maximum to `start..`. It prints `!null` for not-null patterns and parenthesized ` | `-separated debug output for or-patterns.

## Dependencies

The file depends on interned allocation wrappers, stable hashing, `rustc_type_ir` pattern and flag traits, const flag computation, scalar integer helpers, and `TyCtxt` IR printing.

## Integration Points

`Pattern` and `PatternKind` are re-exported by `ty::mod.rs`. Layout code treats `TyKind::Pat` as the base type for size purposes and handles `NotNull` specially for raw pointer size skeletons. Any type-folding or visiting code can rely on the flag and binder metadata supplied here.

## Risks

Range printing assumes `try_to_value` and scalar leaf interpretation are available for supported integer, unsigned, and char constants. Or-pattern flag aggregation assumes the list is non-empty. Incorrect flag or binder computation would cause type visiting and binder-sensitive queries to miss contained const dependencies.

## Test and Build Signals

Signals include pretty/debug output for range patterns ending at maximum values, or-patterns, and `!null`; type flag propagation through const bounds; layout tests for pattern types; and compile checks that pattern interning preserves stable hashing and equality.
