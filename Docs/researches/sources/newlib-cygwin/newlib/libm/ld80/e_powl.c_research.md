# Research: sources/newlib-cygwin/newlib/libm/ld80/e_powl.c

## Purpose
Implements 80-bit `powl(x, y)` using Cephes/Moshier-style table-assisted logarithm and exponential approximations.

## Important APIs/data structures
The exported API is `powl`. Helpers include `__polevll`, `__p1evll`, `reducl`, and `powil`. Tables `A`, `B`, `P`, `Q`, and `R` support log and exp approximation. Static globals `z`, `w`, `W`, `Wa`, `Wb`, `ya`, `yb`, and `u` are scratch state.

## Control flow
The function first handles zero/one exponents, NaNs, infinities, signed zero, negative bases, and integer exponents. Small integer powers may use `powil`. General positive magnitude flow normalizes the base, finds a table interval, computes `log2(x)` in split form, multiplies by split `y`, checks overflow/underflow, evaluates `2**fraction`, scales by integer exponent, and applies sign for negative bases with odd integer exponents.

## Dependencies
Depends on `float.h`, `math.h`, `math_private.h`, `floorl`, `frexpl`, `ldexpl`, `fabsl`, `isfinite`, and `nan_mix`.

## Integration points
Provides the `ld80` public power function. Unlike `ld128/e_powl.c`, this implementation uses static scratch globals, so reentrancy/thread-safety may depend on execution model.

## Risks
Static scratch variables are a concurrency risk. Negative-base integer classification and overflow/underflow threshold logic are complex. Comments mention historical error-message behavior not implemented here.

## Test/build signals
Tests should cover NaNs, infinities, signed zeros, negative base odd/even/non-integer exponents, integer-power fast path, values near one, large positive/negative `y`, overflow, and underflow.
