# Research: sources/rust/src/tools/clippy/clippy_lints/src/read_zero_byte_vec.rs

## Purpose
Implements `READ_ZERO_BYTE_VEC`, detecting reads into zero-length `Vec`s, especially `Vec::with_capacity`, where capacity is allocated but length remains zero.

## Important APIs/Data Structures
`ReadVecVisitor` tracks a target local, the first read expression, and whether the vector was resized. `first_stmt_containing_expr` finds insertion points for resize suggestions.

## Control Flow
`check_block` scans local vector initializations, then visits the enclosing block looking for `read` or `read_exact` calls receiving `&mut vec`. If a resize occurs before the read, traversal stops as valid. Capacity initializers get a suggested `resize(len, 0)` insertion.

## Dependencies
Uses `clippy_utils::higher::get_vec_init_kind`, enclosing-block lookup, snippets, indentation, HIR visitor traversal, and rustc local resolution.

## Integration Points
Runs as a late lint over blocks and is tied to `VecInitKind` classification shared with other vector lints. It recognizes standard `read`/`read_exact` method names, not trait identity.

## Risks
Control-flow awareness is limited to syntactic visitation order. Custom zero-byte read semantics are possible but unlikely. Aliases, helper methods, or complex mutations may be missed.

## Test/Build Signals
Tests should cover `with_capacity` constant and expression capacities, `Vec::new`, `vec![]`, `read`, `read_exact`, resize before read, macro spans, and nested block insertion formatting.
