# Research: sources/uclibc-ng/libc/signal/sigjmp.c

## Purpose
Implements helper state saving for the `sigsetjmp` macro.

## Important APIs/Data Structures
`__sigjmp_save(sigjmp_buf env, int savemask)` records whether the signal mask was saved and stores it in `env[0].__saved_mask`.

## Control Flow
If `savemask` is nonzero, it calls `sigprocmask(SIG_BLOCK, NULL, ...)`; the boolean result goes into `__mask_was_saved`, then the helper returns `0`.

## Dependencies
Depends on `<setjmp.h>`, `<signal.h>`, `and <stddef.h>`.

## Integration Points
Integrated with `sigsetjmp`/`siglongjmp` ABI through the layout of `sigjmp_buf`.

## Risks
Any change in jmp buffer layout or mask-save semantics affects nonlocal jumps after signal handlers.

## Test/Build Signals
Tests should use `sigsetjmp(env, 1)` and `siglongjmp` with a modified signal mask to confirm restoration semantics in the matching longjmp code.
