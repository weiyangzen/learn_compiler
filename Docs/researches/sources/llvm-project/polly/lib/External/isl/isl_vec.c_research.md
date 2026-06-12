# Research: sources/llvm-project/polly/lib/External/isl/isl_vec.c

## Purpose

`isl_vec.c` implements reference-counted integer vectors used by isl internals. It provides allocation, resizing, copy-on-write, element access, vector arithmetic, normalization, sorting, insertion/removal/move operations, reordering, printing, and conversion between vector elements and `isl_val`.

## Important APIs and Data Structures

- `struct isl_vec` is defined privately with `ref`, `isl_ctx *ctx`, `size`, `isl_int *el`, and backing `isl_blk block`.
- Lifecycle APIs include `isl_vec_alloc()`, `isl_vec_copy()`, `isl_vec_dup()`, `isl_vec_cow()`, and `isl_vec_free()`.
- Size/storage operations include `extend`, `expand`, `zero`, `zero_extend`, `concat`, `drop_els`, `insert_els`, `insert_zero_els`, `add_els`, `move_els`, and `reorder`.
- Arithmetic and predicates include `is_zero`, `is_equal`, `set`, `set_si`, `set_val`, `clr`, `lcm`, `ceil`, `normalize`, `neg`, `scale`, `fdiv_r`, `add`, and `sort`.
- I/O helpers include `isl_printer_print_vec()` and `isl_vec_dump()`.

## Control Flow

Allocation reserves an `isl_blk` of `isl_int` elements and stores its data pointer in `el`. Mutating operations first call `isl_vec_cow()` when they may alter shared vectors. Resizing extends the underlying block and refreshes `size` and `el`; zero-extension clears only newly added elements. Insert and move operations often allocate a fresh vector to avoid overlapping-copy complexity.

Element setters validate bounds and integer-valued `isl_val` inputs. Vector arithmetic delegates to `isl_seq` helpers for bulk integer operations. Reordering allocates a new destination vector of `offset + r->dst_len`, copies prefix elements, clears new positions, then copies source elements according to the reordering map.

## Dependencies

The file includes `isl_ctx_private.h`, `isl_seq.h`, `isl_val_private.h`, and `isl_vec_private.h`. It depends on `isl_blk` for allocation, `isl_seq` for bulk integer manipulation, `isl_printer` for output, and `isl_reordering` for reorder operations.

## Integration Points

`isl_vec` supports matrix, affine, constraint, and coefficient manipulation in isl. It integrates with `isl_val` by returning integer elements as values and accepting integer values for assignment. Reordering support connects vectors to parameter/dimension alignment infrastructure.

## Risks

Bounds checks are critical because most operations work directly on `isl_int` arrays. Some functions allocate new vectors rather than mutating, so ownership of the old vector is consumed. `isl_vec_sort()` does not call copy-on-write before sorting, so callers must respect its ownership semantics. Rational-vector helpers such as `isl_vec_ceil()` assume the denominator is stored in element zero.

## Test and Build Signals

Tests should cover allocation and freeing under shared references, extension and zero-extension, element get/set with bounds failures, concat, arithmetic, normalization, sorting, drop/insert/move edge cases, reordering with offsets, and printing. Build signals include successful compilation with the active `isl_int`, `isl_blk`, `isl_seq`, and reordering implementations.
