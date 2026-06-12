# Research: sources/newlib-cygwin/winsup/cygwin/math/atan2l.c

Purpose: Implements long-double two-argument arctangent. It selects x87 `fpatan` on x86_64 or a double fallback when long double equals double.

Important APIs/data structures: Exports `long double atan2l(long double y, long double x)`. Uses inline assembly constraint `"u"` for `y` and `"0"` for `x`, or calls `atan2((double)y, (double)x)` in the fallback.

Control flow: Initializes `res`, executes `fpatan` with `y` and `x` on the x87 stack for x86_64, otherwise calls the fallback. The result follows quadrant behavior provided by `fpatan` or `atan2`.

Dependencies: Includes `<math.h>` and requires x87 inline assembly support on x86_64.

Integration points: Provides `atan2l`, used directly by math callers and by complex argument functions such as `cargl`.

Risks: Correct handling of signed zeros, infinities, and NaNs depends on x87/libm behavior. Assembly constraints must place operands in the right x87 registers.

Test/build signals: Tests should cover all quadrants, signed zeros, infinities, NaNs, fallback-target builds, and consistency with `cargl`.
