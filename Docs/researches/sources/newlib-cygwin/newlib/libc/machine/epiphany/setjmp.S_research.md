# Research: sources/newlib-cygwin/newlib/libc/machine/epiphany/setjmp.S

## Purpose
Implements Epiphany `_setjmp`/`_longjmp` and aliases them to `setjmp`/`longjmp`.

## Important APIs/Data Structures
Exports `_setjmp`, `setjmp`, `_longjmp`, and `longjmp`. The buffer stores `lr`, paired callee registers `r4-r11`, `r32-r39`, and `sp`.

## Control Flow
`_setjmp` saves context and returns zero. `_longjmp` restores context, loads SP, computes return value as `val` or one if zero, and jumps through restored `lr`.

## Dependencies
Depends on Epiphany assembly syntax, double-register stores/loads, and ABI register preservation rules.

## Integration Points
Built as Epiphany libc nonlocal jump support and provides both underscored and non-underscored symbols.

## Risks
Risks include alias consistency, buffer alignment for `strd/ldrd`, and ensuring `lr` restoration returns to the saved site.

## Test/Build Signals
Assemble for Epiphany and test both symbol spellings, zero conversion, SP restoration, and preserved registers.
