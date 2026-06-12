# Research: sources/rust/compiler/rustc_lint/src/let_underscore.rs

## Purpose

`let_underscore.rs` implements lints for `let _ = expr` patterns that immediately drop a value instead of binding it for the rest of the scope. `LET_UNDERSCORE_DROP` covers any top-level wildcard binding of a type with nontrivial drop, while `LET_UNDERSCORE_LOCK` is deny-by-default for synchronization guard values because immediate unlock is usually a serious bug.

## Important APIs and Data Structures

- `LET_UNDERSCORE_DROP`: allow-by-default lint for non-binding lets on types with destructors.
- `LET_UNDERSCORE_LOCK`: deny-by-default lint for non-binding lets on synchronization locks.
- `LetUnderscore`: late lint pass.
- `SYNC_GUARD_SYMBOLS`: diagnostic symbols for `MutexGuard`, `RwLockReadGuard`, and `RwLockWriteGuard`.
- Diagnostics use `NonBindingLet` and `NonBindingLetSub`.

## Control Flow

`check_local` ignores locals introduced for async fn lowering. It then walks the local pattern recursively. A `top_level` flag distinguishes the outer pattern from nested subpatterns: `LET_UNDERSCORE_DROP` only fires for a top-level wildcard, while `LET_UNDERSCORE_LOCK` can fire on nested wildcard subpatterns to avoid missing lock guards.

For each wildcard pattern, the pass gets the pattern type and exits if it does not need drop. If the type is `Result<T, _>`, it inspects `T`, allowing `let _ = mutex.lock()`-style results to be treated as potential locks. It then checks whether the relevant ADT is one of the synchronization guard diagnostic items. Diagnostics include a suggestion span for the wildcard and, when the initializer is available at top level, spans that can wrap the initializer in an explicit `drop(...)`. Assignment desugaring is tracked for diagnostic wording.

## Dependencies

The file depends on HIR local statements and pattern walking, type information from late lint context, diagnostic item recognition, `needs_drop`, `MultiSpan`, and diagnostics in `crate::lints`.

## Integration Points

`LetUnderscore` is registered in `lib.rs` as a builtin module late lint pass. `lib.rs` also places `LET_UNDERSCORE_DROP` and `LET_UNDERSCORE_LOCK` in the `let_underscore` lint group, allowing users to control both together.

## Risks

The lock lint intentionally accepts possible false positives for nested patterns because missing an immediate lock drop is worse than extra warnings. The drop lint is narrower to avoid warning on ordinary destructuring patterns. Type detection relies on diagnostic item symbols and only explicitly handles `Result<T, _>` wrapping. The `top_level` flag is mutated during recursive pattern walking, so changes to traversal order could affect classification.

## Test/Build Signals

Build signals include successful late-pass registration and lint-group registration in `lib.rs`. Behavioral tests should cover top-level `let _ = DropType`, explicit `drop` suggestions, synchronization guards, `Result<MutexGuard, _>`, nested wildcard guard patterns, nested non-lock drop suppression, async fn lowering suppression, and assignment-desugar diagnostics.
