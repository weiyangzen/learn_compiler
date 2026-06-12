# Research: sources/newlib-cygwin/newlib/libc/machine/cris/sys/signal.h

## Purpose
Defines CRIS/Linux-compatible signal types, constants, and POSIX signal helper macros/prototypes.

## Important APIs/Data Structures
Important APIs include `sigset_t`, `__sighandler_t`, `_sig_func_ptr`, `struct sigaction`, `SA_NOCLDSTOP`, `SIG_*` numbers, `NSIG`, `sigprocmask`, signal-set macros, and optional Issue 8 `sig2str`/`str2sig` declarations.

## Control Flow
Header control flow is preprocessor visibility gating. Signal-set operations are macro-expanded bit operations over an unsigned long.

## Dependencies
Depends on `_ansi.h`, `<sys/features.h>`, `<sys/types.h>`, and Linux/CRIS signal numbering. It may include `<signal.h>` to mimic glibc equivalence when needed.

## Integration Points
Used by CRIS libc syscall wrappers and applications requiring signal constants compatible with the CRIS Linux kernel.

## Risks
Risks include signal-number drift, limited `sigset_t` width for higher realtime signals, macro side effects in `sigaddset`-style definitions, and recursive include behavior with `<signal.h>`.

## Test/Build Signals
Compile POSIX and miscellaneous visibility modes; runtime/syscall tests should validate `kill`, `sigprocmask`, and signal-set operations.
