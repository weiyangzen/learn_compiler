# Research: sources/newlib-cygwin/newlib/libc/machine/sparc/setjmp.S

## Purpose
Implements SPARC `setjmp`, `_setjmp`, `longjmp`, and `_longjmp` without signal-mask restoration, saving enough register-window state to resume a caller context.

## Important APIs/Data Structures
Exports assembly entry point(s) `setjmp`, `_setjmp`, `longjmp`, `_longjmp`. It defines local entry macros that account for user label and register prefixes, and stores stack pointer, return pc, frame pointer, and `%o7` in the jump buffer.

## Control Flow
The save path flushes register windows with `ta 0x03`, records caller state, and returns zero. The restore path flushes windows, converts a zero requested value to one, reloads locals and input registers from the saved stack frame, restores return/frame registers from the jump buffer, and jumps back through `%o7 + 8`.

## Dependencies
Depends on SPARC register-window semantics, trap `0x03` for flushing windows, assembler prefix macros, and the newlib `jmp_buf` layout expected by SPARC headers.

## Integration Points
Provides the low-level implementation behind public `setjmp.h` APIs for SPARC newlib builds and supports context-switch style users that rely on `_setjmp` behavior.

## Risks
ABI risks are high: jump-buffer slot order, register-window flushing, stack-frame assumptions, and the non-restored signal-mask behavior must match callers exactly.

## Test/Build Signals
Build signals are successful SPARC assembly and exported symbols. Runtime signals are setjmp/longjmp tests that validate nonzero longjmp returns, stack unwinding, local/input register restoration, and context-switch uses.
