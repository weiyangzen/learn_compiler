# Research: sources/rust-clippy/clippy_lints/src/uninit_vec.rs

## Purpose
Defines `UNINIT_VEC`, detecting adjacent `Vec` initialization/reservation followed by unsafe `set_len` that creates uninitialized or out-of-bounds elements.

## Important APIs/Data Structures
Helpers include `handle_uninit_vec_pair`, `TargetVec`, `VecLocation`, `extract_init_or_reserve_target`, `is_reserve`, and `extract_set_len_self`.

## Control Flow
`check_block` scans adjacent statement pairs and final statement/expression pairs in the same syntax context. It extracts the initialized or reserved vector target, matches it against the later `set_len` receiver, checks element validity for uninitialized values, and emits either reserve-buffer or empty-vec diagnostics.

## Dependencies
Uses HIR statements/expressions, `get_vec_init_kind`, `SpanlessEq`, diagnostic item resolution, lint-allow checks, and `is_uninit_value_valid_for_ty`.

## Integration Points
Registered as a late block lint and intentionally limited to directly adjacent statements.

## Risks
The adjacency limitation misses separated initialization patterns. Spanless expression equality and macro contexts can affect matching. `MaybeUninit` and other valid-uninit types must remain allowed.

## Test/Build Signals
Test `Vec::new/default/with_capacity`, `reserve`, assignment targets, method receivers, allowed enclosing unsafe blocks, `MaybeUninit<T>`, adjacent-only behavior, and macro contexts.
