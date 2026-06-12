# Research: sources/valgrind/none/tests/riscv64/allexec.c

## Purpose
This test verifies exec-family behavior across RV64 test binaries, including bi-arch prerequisite links named `allexec32` and `allexec64`.

## Important APIs/data structures
Macro `S` prints and flushes. Macro `FORKEXECWAIT(exec_call)` forks, runs an exec call in the child, waits in the parent, and prints `child exited`. `test_allexec()` invokes `execlp` and `execve`.

## Control flow
If invoked as `allexec exec`, `main()` announces and tests `./allexec32`, then `./allexec64`, using several argument forms. Otherwise it prints `program exec-ed:` followed by all received arguments.

## Dependencies
The file depends on `fork`, `wait`, `execlp`, `execve`, `environ`, and prerequisite symlinks or binaries prepared outside this source.

## Integration points
It exercises Valgrind exec handoff, argument propagation, environment propagation, and architecture variant selection in the RV64 none-test suite.

## Risks
The test requires prepared `allexec32`/`allexec64` names. On single-arch builds those may point to the same executable, so expected behavior comes from harness setup rather than source alone.

## Test/build signals
Expected output includes `will exec` lines, child argument summaries, and `child exited`. `exec failed`, fork/wait errors, or missing prerequisite links indicate setup or exec-wrapper failure.
