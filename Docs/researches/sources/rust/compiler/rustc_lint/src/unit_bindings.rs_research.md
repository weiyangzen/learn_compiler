# Research: sources/rust/compiler/rustc_lint/src/unit_bindings.rs

## Purpose

This file defines the `unit_bindings` lint, which detects local `let` bindings whose inferred type is unit `()` and whose initializer also produces unit. It targets accidental bindings like `let x = vec.sort();` while avoiding explicit unit patterns and macro-generated code.

## Important APIs and Data Structures

- `UNIT_BINDINGS`: allow-by-default lint declaration.
- `UnitBindings`: `LateLintPass` created by `declare_lint_pass!`.
- `UnitBindingsDiag`: diagnostic payload imported from `crate::lints`.

## Control Flow

`check_local` runs for each HIR `LetStmt`. It emits only when all conditions hold: the local span is not from macro expansion, type-check results are available, the local has an initializer, the initializer type is unit, the local binding type is unit, there is no explicit type annotation, the initializer is not the explicit unit tuple `()`, and the pattern is not the explicit unit tuple pattern `()`.

When those filters pass, the lint is emitted at the whole local span with the pattern span labeled.

## Dependencies

The pass depends on late lint type-check results, HIR `LetStmt`, `ExprKind::Tup([])`, `PatKind::Tuple([], ..)`, and the compiler's canonical unit type from `tcx.types.unit`.

## Integration Points

The lint integrates as a late pass because it requires inferred types. It intentionally coexists with user-written `let _ = expr`, `let () = expr`, and typed unit bindings by suppressing cases where the user made the unit nature explicit.

## Risks

The lint is sensitive to inference and macro expansion spans. If type-check results are unavailable, it silently skips. It does not inspect identifier names or pattern shape beyond excluding unit tuple patterns, so broader pattern cases with unit type may warn when allowed by the lint's policy.

## Test/Build Signals

Tests should cover accidental unit bindings, explicit `let _: ()`, explicit `let ()`, explicit `let x = ()`, wildcard/underscore patterns, macro expansion suppression, and initializer expressions returning unit from methods or functions. Build signals are mainly changes to HIR let representation or type-check result accessors.
