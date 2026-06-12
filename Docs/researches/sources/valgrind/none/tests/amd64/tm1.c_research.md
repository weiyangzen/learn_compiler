# Research: sources/valgrind/none/tests/amd64/tm1.c

## Purpose
This is a small Restricted Transactional Memory test for Haswell-style TSX instructions. It checks Valgrind support for `xbegin`, `xend`, `xtest`, and `xabort` enough to decode and provide expected non-transactional behavior.

## Important APIs/Data Structures
`transactionally_apply()` takes a callback and argument, enters a transaction with `xbegin`, calls the callback, then either executes `xend` and returns success or lands at a failure label and returns zero. `testfn()` is an empty callback.

## Control Flow
`main()` calls `transactionally_apply(testfn, NULL)` and expects failure (`ok = 0`). It then executes `xtest`, captures ZF via `setz`, and expects not-in-transaction (`ZF = 1`). Finally it executes `xabort $0x1` outside a transaction and prints that it behaves as a nop.

## Dependencies
The file uses `<stdio.h>`, `<stdlib.h>`, GCC inline assembly, and TSX/RTM instruction mnemonics.

## Integration Points
The amd64 makefile distributes `tm1.vgtest`, `tm1.stderr.exp`, and `tm1.stdout.exp`, and conditionally builds `tm1` with `xacq_xrel` when the test gate allows transactional-memory tests.

## Risks
Native behavior depends on CPU TSX availability and whether RTM is disabled by microcode. The expected output assumes Valgrind's chosen RTM model fails transactions rather than executing them successfully.

## Test/Build Signals
Expected stdout reports `transactionally_apply: ok = 0`, `xtest: rflags.Z = 1`, and that `xabort` outside a transaction is a nop.
