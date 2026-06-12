# Research: sources/rust/src/tools/clippy/clippy_lints/src/manual_hash_one.rs

## Purpose
Detects manual `BuildHasher::hash_one` implementations built from `build_hasher`, `Hash::hash`, and `Hasher::finish`, then suggests replacing the sequence with `builder.hash_one(&value)`.

## Important APIs/Data Structures
The lint is `MANUAL_HASH_ONE`, implemented by `ManualHashOne { msrv }` as a `LateLintPass`. The main entry point is `check_local`, which inspects a mutable local binding. It uses HIR nodes such as `LetStmt`, `StmtKind`, `ExprKind::MethodCall`, `PatKind::Binding`, and `BindingMode::MUT`. It relies on `is_local_used` and `local_used_once` to track the temporary hasher.

## Control Flow
The pass starts at a `let mut hasher = builder.build_hasher()` local. It locates following block statements that use that local, requires a `value.hash(&mut hasher)` statement, then requires one later use in a `hasher.finish()` call. If no other statement references the hasher and the MSRV supports `BuildHasher::hash_one`, it deletes the local and hash statements and replaces `finish()` with `builder.hash_one(&value)`.

## Dependencies
It depends on `clippy_config::Conf` for MSRV, `clippy_utils::diagnostics`, `clippy_utils::visitors`, `MaybeDef`/`MaybeTypeckRes`, source span extraction, Rust HIR, and diagnostic items for `Hash`.

## Integration Points
Registered as a standalone late lint pass. It integrates with Clippy's MSRV table through `msrvs::BUILD_HASHER_HASH_ONE` and with type resolution to confirm the `hash` call comes from the `Hash` trait.

## Risks
The lint is intentionally narrow: it only catches adjacent block-level patterns with a mutable local and simple method-call shape. Source text extraction failure suppresses suggestions. It relies on local-use analysis to avoid deleting a hasher that is used elsewhere.

## Test/Build Signals
Relevant tests should cover simple machine-applicable rewrites, extra hasher uses, macro-expanded code, unsupported MSRV, non-`Hash::hash` methods named `hash`, and block trailing-expression `finish()` placement.
