# Research: sources/newlib-cygwin/winsup/cygwin/math/truncl.c

## Purpose
`truncl.c` implements long-double truncation toward zero. On platforms where `long double` is just `double`, it delegates to `trunc`; otherwise it temporarily changes the x87 rounding mode and uses `frndint`.

## Important APIs/Data Structures
- `long double truncl(long double _x)` is the public function.
- `FE_CW_ROUND_MASK` and `FE_CW_ROUND_SHIFT` identify the x87 control-word rounding bits.
- `FE_TOWARDZERO` supplies the rounding-mode value.
- Local `saved_cw` and `tmp_cw` store the original and temporary FPU control words.

## Control Flow
If `__SIZEOF_LONG_DOUBLE__ == __SIZEOF_DOUBLE__`, the function returns `trunc(_x)`. Otherwise it saves the x87 control word with `fnstcw`, rewrites the rounding bits to toward-zero, loads the temporary control word, executes `frndint` on the input to round to an integer according to that mode, restores the saved control word, and returns the result.

## Dependencies
- `<fenv.h>` supplies floating-environment constants.
- `<math.h>` supplies `trunc` for double-sized long double builds.
- x87 inline assembly is required for true extended-precision builds.

## Integration Points
- Provides the C99 `truncl` libm symbol.
- Interacts directly with the thread's x87 floating-point environment.
- Shares fallback behavior with the double `trunc` implementation when long double has no extra precision.

## Risks
- The control word must be restored on every path; this implementation has no early exit after changing it.
- It does not explicitly mask or restore floating-point exceptions beyond the control word.
- The x87 path assumes long-double arithmetic is performed through x87 registers.
- Delegating to `trunc` may lose distinction if a platform exposes a different long-double ABI while reporting equal size.

## Test/Build Signals
- Tests should cover positive and negative fractional values, integral values, large magnitudes, signed zero, NaN, and infinities.
- Floating-environment tests should verify the caller's rounding mode is restored.
- Builds should cover both `long double == double` and extended long-double configurations.
