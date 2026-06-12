# Research: sources/valgrind/none/tests/s390x/allexec.c

**Purpose:** This program tests exec-family behavior by optionally re-executing prepared `allexec32` and `allexec64` links through several exec call shapes, then printing the argv observed by the executed program.

**Important APIs/data structures:** The important macro APIs are `S(...)`, which prints and flushes stdout, and `FORKEXECWAIT(exec_call)`, which forks, runs an exec call in the child, waits in the parent, and prints a completion marker. `test_allexec()` runs `execlp()` with no extra args, `execlp()` with constant args, and `execve()` with an explicit argv and inherited `environ`.

**Control flow:** If `main()` receives exactly one argument equal to `exec`, it announces and tests `./allexec32` and `./allexec64`. Otherwise it prints `program exec-ed:` followed by all current arguments.

**Dependencies:** It includes process-control headers for `fork`, `exec`, and `wait`, plus `string.h` and stdio. The test requires prerequisite links named `allexec32` and `allexec64`, prepared outside this file as described in the source comment.

**Integration points:** `Makefile.am` builds `allexec` as a check program with a warning suppression flag. It supports Valgrind exec tracking across single-arch and bi-arch test setups.

**Risks:** Missing prerequisite links cause child exec failures. The macro only prints perror text for fork/wait/exec issues and then continues, so expected-output differences are the primary failure signal. Platform exec semantics around NULL argv are handled by using a non-NULL argv for `execve`.

**Test/build signals:** A passing run under prepared conditions prints the expected exec chain and child completion lines. Build is straightforward C but runtime requires the fixture links and a working fork/exec environment.
