# Research: sources/valgrind/memcheck/tests/origin6-fp.c

## Purpose

`origin6-fp.c` stresses Memcheck origin tracking through large floating-point arrays. It creates multi-megabyte matrices, makes one byte of one `double` undefined, propagates that value through smoothing and summation, and then reaches an integer conditional whose definedness should still carry origin information.

## Important APIs and Data Structures

Important functions are `alloc_square_array`, `setup_arr`, `do3x3smooth`, `sum`, and `main`. The main data structures are `double **` square matrices allocated row by row. The Memcheck API `VALGRIND_MAKE_MEM_UNDEFINED` marks a single byte of the central matrix element undefined.

## Control Flow

`main` allocates a 2300 by 2300 matrix, initializes it, marks one byte undefined, smooths the matrix twice with 3 by 3 averaging, sums the final matrix, scales the result, casts it to `int`, and compares it with the expected value. The cast is used to funnel the undefined floating-point computation into a single conditional branch.

## Dependencies

The test depends on `assert`, `stdio`, `stdlib`, and `../memcheck.h`. It also depends on compiler optimization, as the file comment says it needs to be compiled with `-O`.

## Integration Points

It integrates with Memcheck's origin-tag cache, especially the secondary origin cache, because the uninitialized matrix data volume is large enough to push many non-zero origin-tag lines through cache paths.

## Risks

Changing array size, optimization level, or arithmetic structure can reduce pressure on origin caches or alter the generated branches. The allocations are large, so constrained hosts can fail for environmental rather than Memcheck reasons.

## Test and Build Signals

Expected execution prints `Test succeeded.` and exits zero. Under Memcheck, useful signals are preserved origin diagnostics for the final conditional and no assertion failure from allocation or result mismatch.
