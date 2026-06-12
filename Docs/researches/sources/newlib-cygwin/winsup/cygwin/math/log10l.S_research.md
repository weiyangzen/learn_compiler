# Research: sources/newlib-cygwin/winsup/cygwin/math/log10l.S

## Purpose
Implements `log10l`, the long-double base-10 logarithm, in architecture-specific assembly.

## Important APIs/Data Structures
The exported entry is declared with `.globl __MINGW_USYMBOL(log10l)` or related symbol macros. Important state includes SSE registers, x87 stack/control word, ARM FPSCR, integer scratch registers, and caller-provided pointer arguments where applicable.

## Control Flow
The assembly uses x87 log instructions and constants to compute log base 10. Conditional assembly selects the active architecture path, and labels split normal, special-value, and return handling.

## Dependencies
Includes `_mingw_mac.h` for symbol decoration and uses architecture preprocessor branches such as x86_64, i386, ARM, or x87-specific instruction sequences depending on the file.

## Integration Points
Exports `log10l` or an internal helper symbol through `__MINGW_USYMBOL(...)` for the runtime math library. C callers reach it through standard math declarations or through template helper calls.

## Risks
Assembly paths are ABI-sensitive: argument registers/stack slots, x87 control-word restoration, SEH annotations, symbol decoration, and exception flags must remain correct on every supported architecture.

## Test/Build Signals
Build signals include successful assembly on each targeted architecture and expected symbol export. Runtime tests should cover normal values, signed zero, subnormals, infinities, NaNs, current rounding mode, and exception behavior relevant to the function.
