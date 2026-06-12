# Research: sources/newlib-cygwin/newlib/libc/machine/hppa/setjmp.S

## Purpose
Implements HPPA `setjmp` and `longjmp`, optionally saving floating-point callee state.

## Important APIs/Data Structures
Exports `setjmp` and `longjmp` with HPPA `.EXPORT` metadata. The buffer stores `sp`, `rp`, general registers `r3-r18`, `dp`, and optionally `fr12-fr15` as word pairs.

## Control Flow
`setjmp` stores registers sequentially through the buffer pointer and returns zero in `ret0`. `longjmp` reloads the same state, restores optional FP registers via stack temporaries for alignment, maps zero `val` to one, and branches through restored `rp`.

## Dependencies
Depends on `DEFS.h`, HPPA calling convention, `.CALLINFO` metadata, optional `FP` macro, and jmp buffer size/alignment.

## Integration Points
Built as HPPA libc nonlocal jump support.

## Risks
Risks include FP save alignment, buffer layout mismatch, restoring `sp` before using stack temporaries, and maintaining zero-to-one conversion with HPPA conditional clear semantics.

## Test/Build Signals
Build HPPA soft-float and FP variants if supported. Runtime tests should check general/FP register preservation, SP restoration, zero/nonzero return values, and nested jumps.
