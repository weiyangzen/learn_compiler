# Research: sources/newlib-cygwin/winsup/cygwin/math/tanl.S

## Purpose
`tanl.S` implements long-double tangent in assembly for x86-family targets. It uses x87 `fptan` directly and falls back to argument reduction with `fprem1` when the x87 status word reports incomplete reduction.

## Important APIs/Data Structures
- `__MINGW_USYMBOL(tanl)` is the exported assembly symbol.
- x87 instructions `fldt`, `fptan`, `fnstsw`/`fstsw`, `fprem1`, `fldpi`, `fxch`, `fstp`, and `fstpt` implement the calculation.
- The x86_64 branch follows the Windows x64 long-double return convention by writing to the result pointer in `%rcx` and reading the input pointer from `%rdx`.
- The i386 branch takes the long-double argument from the stack and returns through the x87 register stack.

## Control Flow
On x86_64, the function loads the input from `(%rdx)`, executes `fptan`, and checks status bit `0x400`. If reduction completed, it pops the extra `1.0` pushed by `fptan`, zeroes the high padding word of the destination, stores the 80-bit result to `(%rcx)`, returns `%rcx`, and exits. If reduction is incomplete, it loads `2*pi`, repeatedly applies `fprem1` until the status bit clears, discards the reduction helper value, reruns `fptan`, and stores the result. The i386 path mirrors this but returns directly in the x87 register. If `long double` is the same size as `double`, the file branches to `tan`.

## Dependencies
- `<_mingw_mac.h>` supplies `__MINGW_USYMBOL`.
- Target macros `__x86_64__`, `__i386__`, and `__SIZEOF_LONG_DOUBLE__` select the supported ABI path.
- Relies on x87 hardware and assembler syntax accepted by the mingw/Cygwin build.

## Integration Points
- Exports the runtime `tanl` symbol for libm.
- Cooperates with ABI-specific C callers that pass or receive long-double values differently on i386 and x86_64.
- Uses hardware argument reduction rather than sharing Cephes C helpers.

## Risks
- x87 `fptan` and `fprem1` behavior can be sensitive to precision mode and very large inputs.
- The x86_64 path explicitly clears the storage padding at offset 8, which is ABI-specific.
- The non-x86 `long double == double` branch assumes a callable `tan` symbol and compatible branch instruction syntax.
- Unsupported platforms fail assembly with `.error`.

## Test/Build Signals
- Assembler builds should be checked on both i386 and x86_64.
- ABI tests should verify correct long-double argument passing and return storage.
- Math tests should cover small inputs, values near odd multiples of `pi/2`, very large inputs requiring `fprem1`, NaN, and infinity.
