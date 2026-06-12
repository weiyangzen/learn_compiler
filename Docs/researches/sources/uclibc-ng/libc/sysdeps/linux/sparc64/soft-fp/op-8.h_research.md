# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/op-8.h

## Purpose

`op-8.h` provides a minimal eight-word fraction backend used as supporting infrastructure for wider intermediate results. The file explicitly contains only the few operations needed by the four-word backend.

## Important APIs and Data Structures

`_FP_FRAC_DECL_8(X) declares X_f[8]. The exported operations are high/low/word access plus _FP_FRAC_SLL_8`, `_FP_FRAC_SRL_8`, `and _FP_FRAC_SRS_8`. The sticky right shift records whether discarded words or bits were nonzero and sets the final low bit.

## Control Flow

All behavior is macro-expanded. Shift macros calculate a whole-word skip and an intra-word shift amount, move limbs forward or backward, and zero vacated words. Sticky right shift accumulates discarded state before setting `X_f[0]`.

## Dependencies

The header depends on `_FP_W_TYPE`, `_FP_I_TYPE`, `and _FP_W_TYPE_SIZE` from the soft-fp environment. It has no direct architecture assembly dependency.

## Integration Points

The four-word backend can use eight-word temporaries for double-width arithmetic, especially multiplication and normalization paths. Quad precision on small word-size hosts may indirectly depend on these helpers.

## Risks

The main risks are off-by-one loop bounds, undefined behavior when shift counts equal the word size, and incorrect sticky propagation when a shift discards only whole words or only partial bits.

## Test and Build Signals

Builds that instantiate `_FP_FRAC_SLL_8`, `_FP_FRAC_SRL_8`, `and _FP_FRAC_SRS_8` are the first signal. Arithmetic tests should include shifts of zero, exact word multiples, one less than a word, one more than a word, and shifts that discard nonzero low limbs.
