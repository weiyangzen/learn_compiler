# Research: sources/valgrind/memcheck/tests/amd64-solaris/context_rflags2.c

## Purpose
Tests definedness propagation of overflow and sign flags through an asynchronously delivered Solaris signal.

## Important APIs/Data Structures
Uses `OBIT`/`SBIT`, uninitialized heap-derived `x1`, SIGALRM, saved-RIP rewrite to `break_out`, and `pushfq`/`popq` to capture RFLAGS.

## Control Flow
Main makes OF/SF depend on `x1`, spins until SIGALRM, handler copies context and redirects RIP, and main checks that OF/SF appear uninitialized in both handler context and post-return flags.

## Dependencies
Depends on Solaris signal context, amd64 flags behavior, alarm delivery, and Memcheck flag definedness modeling.

## Integration Points
Built with uninitialized-warning suppression and compared against `context_rflags2.stderr.exp`.

## Risks
The source notes an expected limitation: rflags in the signal handler may be approximate and always initialized. This makes the test a sensitive marker for known behavior.

## Test/Build Signals
Passing/failing signal is encoded by the expected stderr file; assertion behavior reflects whether Memcheck models undefined flags as the test expects.
