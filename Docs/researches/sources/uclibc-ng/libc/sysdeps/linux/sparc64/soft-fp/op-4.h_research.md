# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/op-4.h

## Purpose

`op-4.h` implements the four-word fraction backend. It supports quad precision on hosts with smaller word sizes and provides double-width support for some two-word operations.

## Important APIs and Data Structures

`_FP_FRAC_DECL_4(X)` declares `X_f[4]`. The header defines four-limb copy, set, high/low access, word-index access, left/right/sticky shifts, add/subtract/decrement/add-immediate, comparisons, count-leading-zero, raw pack/unpack, multiplication, division, square root, assemble/disassemble, and copy macros between one-, two-, and four-word fractions.

## Control Flow

Operations are implemented as macro-expanded limb loops or unrolled carry chains. Shift macros compute word skip and intra-word shift counts, then move array elements in the correct direction. Multiplication and division generate wider temporaries and normalize results for rounding.

## Dependencies

The file depends on `_FP_W_TYPE`, `_FP_W_TYPE_SIZE`, `longlong.h helpers`, `and the common soft-fp macro naming scheme. It also uses _FP_FRAC_HIGH_##fs and format-specific masks supplied by precision headers such as quad.h`.

## Integration Points

`quad.h` selects four-word quad operations when `_FP_W_TYPE_SIZE < 64`. `op-2.h` also relies on compatible four-word declarations for double-width products and square root helpers.

## Risks

Risks include array index mistakes in shift loops, sticky-bit loss when entire words are shifted away, carry bugs across four limbs, and mismatches between raw bitfield layout and limb order.

## Test and Build Signals

Useful signals are builds on 32-bit-word configurations, quad arithmetic tests that cross every limb boundary, denormal normalization tests, and truncation/extension tests that copy between one-, two-, and four-word fractions.
