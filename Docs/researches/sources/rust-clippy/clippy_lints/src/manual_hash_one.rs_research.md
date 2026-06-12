# Research: sources/rust-clippy/clippy_lints/src/manual_hash_one.rs

## Purpose
Implements `MANUAL_HASH_ONE`, detecting manual `BuildHasher::hash_one` sequences using `build_hasher`, `Hash::hash`, and `Hasher::finish`.

## Important APIs/Data Structures
`ManualHashOne` stores MSRV. The pass operates from `LetStmt` bindings and relies on local-usage helpers to follow a mutable hasher variable through the containing block.

## Control Flow
`check_local` matches `let mut hasher = builder.build_hasher();`, locates subsequent statements in the parent block that use that hasher, and expects a `value.hash(&mut hasher);` statement followed by a single use in `hasher.finish()`. It rejects any additional hasher use. When MSRV allows `hash_one`, it removes the hasher initialization and hash statement and replaces `finish()` with `builder.hash_one(&value)`.

## Dependencies
Uses HIR parent-node traversal, method diagnostic items for `Hash`, local usage analysis (`is_local_used`, `local_used_once`), MSRV `BUILD_HASHER_HASH_ONE`, and source text extraction.

## Integration Points
Late lint on local statements. It integrates with trait diagnostic metadata for `Hash` to distinguish actual hashing calls.

## Risks
The pattern requires a strict statement order and a single finish use, so equivalent code can be missed. The suggestion keeps a borrow on the hashed value and relies on another lint to remove needless borrows.

## Test/Build Signals
Tests should cover extra hasher uses, finish in trailing expressions, wrong methods, MSRV gating, expanded code, and values with/without required borrowing.
