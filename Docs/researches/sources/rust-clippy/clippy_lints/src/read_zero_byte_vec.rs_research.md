# Research: sources/rust-clippy/clippy_lints/src/read_zero_byte_vec.rs

## Purpose
This file implements `READ_ZERO_BYTE_VEC`, which detects reading into a freshly allocated zero-length `Vec`, especially `Vec::with_capacity`, where capacity does not change the length read by `Read::read` or `read_exact`.

## Important APIs/Data Structures
`ReadVecVisitor` tracks a target local, the first read expression, and whether a resize has occurred. `first_stmt_containing_expr` finds insertion points for resize suggestions. `get_vec_init_kind` classifies vector initializers.

## Control Flow
`check_block` scans let statements. For a binding initialized as a vector, it visits the enclosing block looking for `read` or `read_exact` with `&mut local` before any `local.resize(...)`. If the initializer had a known or expression capacity, it suggests inserting `local.resize(capacity, 0);`; otherwise it emits a warning without a precise fix.

## Dependencies
The lint uses `clippy_utils::higher::get_vec_init_kind`, enclosing-block discovery, snippets, indentation, diagnostics, rustc HIR visitors, and symbol matching for `read`, `read_exact`, and `resize`.

## Integration Points
It is a standalone late lint over blocks but relies on shared vector-initialization classification used by other Clippy vector lints.

## Risks
The visitor is syntactic and tracks only obvious resize calls on the same local. It may miss aliases or custom initialization patterns, and unusual `Read` implementations may intentionally accept zero-byte reads.

## Test/Build Signals
Tests should include `Vec::new`, `vec![]`, `Vec::with_capacity(const)`, capacity expressions, read before/after resize, `read_exact`, nested blocks, and macro-generated statements. Build signals include HIR visitor or `VecInitKind` changes.
