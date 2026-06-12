# Research: sources/valgrind/none/tests/s390x/test_sig.c

## Purpose
Checks signal delivery and preservation/restoration of floating-point control/register state on s390x. It installs both traditional and SA_SIGINFO handlers and raises signals against itself.

## Important APIs/Data Structures
Overrides `_FPU_SETCW` and `_FPU_GETCW` using `sfpc`/`efpc`. `handle_SIG()` and `handle_rt_SIG()` modify FPC, touch floating registers through dummy doubles, print signal information, and exit on SIGSEGV.

## Control Flow
`main()` initializes FPC and doubles, installs handlers for SIGALRM, SIGUSR1, and SIGSEGV, raises SIGALRM and SIGUSR1, prints floating values and FPC, then exits.

## Dependencies
Depends on feature/FPU/signal/ucontext/unistd headers and s390x floating-point-control instructions. No local headers are included.

## Integration Points
Part of s390x signal regression coverage, validating Valgrind signal-frame construction and FP state handling around handlers.

## Risks
Signal and FPC state are architecture- and libc-sensitive. The SIGSEGV trigger is commented out, so the active test only covers user-raised signals unless modified.

## Test/Build Signals
Passing output includes signal information, `One!`, unchanged floating-point values, and an FPC line matching expectations. Failures indicate signal delivery or FP control preservation issues.
