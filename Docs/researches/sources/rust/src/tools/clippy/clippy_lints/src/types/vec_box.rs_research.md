# Research: sources/rust/src/tools/clippy/clippy_lints/src/types/vec_box.rs

## Purpose
This helper detects `Vec<Box<T>>` when `T` is sized and small enough that boxing each element is likely unnecessary.

## Important APIs/Data Structures
The entry point is `pub(super) fn check(cx, hir_ty, qpath, def_id, box_size_threshold) -> bool`. It extracts the `Vec` element type, recognizes `Box<T>`, compares allocator generic arguments, lowers the boxed type, and queries layout size.

## Control Flow
The helper verifies the outer type is `Vec`, first generic argument is `Box<T>`, `T` is sized and has no escaping bound vars, and its layout size is below the configured threshold. It also checks allocator compatibility between `Vec` and `Box`, accepting omitted/default global allocator equivalence. On success it suggests `Vec<T>`.

## Dependencies
It uses `last_path_segment`, lang items for `Box` and global allocator, diagnostic name `Vec`, `lower_ty`, layout querying, sizedness, snippets, and Clippy diagnostics.

## Integration Points
`types/mod.rs` invokes it for non-body path types when type-changing lints are allowed. The threshold comes from `Conf::vec_box_size_threshold`.

## Risks
Removing boxes can change performance or semantics for large, unsized, pinned, or identity-sensitive values. The helper mitigates this by requiring sized small `T` and matching allocators, but the suggestion remains unspecified.

## Test/Build Signals
Tests should cover small and large `T`, unsized types, custom/global allocator combinations, aliases/imports resolving to `Vec` and `Box`, and threshold configuration. Build risk centers on allocator generic representation and layout APIs.
