# Research: sources/valgrind/none/tests/rlimit64_nofile.c

**Purpose:** This file tests 64-bit resource-limit handling for `RLIMIT_NOFILE`. It validates `getrlimit64()`, invalid `setrlimit64()` attempts, lowering the soft open-file limit, and the resulting `EMFILE` behavior when opening `/dev/null`.

**Important APIs/data structures:** The main data structures are `struct rlimit64 oldrlim` and `newrlim`. The important APIs are `getrlimit64`, `setrlimit64`, `open`, `perror`, and `exit`. `_LARGEFILE_SOURCE` and `_LARGEFILE64_SOURCE` enable the 64-bit interfaces.

**Control flow:** `main()` reads the current limit, verifies that setting a soft limit above the hard limit fails with `EINVAL`, verifies that raising the hard limit fails with `EPERM`, lowers the soft limit to half the original value, checks the new values, opens `/dev/null` until descriptors should be exhausted, and confirms the final `open()` fails with `EMFILE`.

**Dependencies:** It includes standard errno, file-control, stdio, stdlib, resource, and unistd headers, plus `fdleak.h`. It depends on a Unix-like system exposing `getrlimit64`/`setrlimit64` and `/dev/null`.

**Integration points:** This is a Valgrind syscall/resource-limit regression test. `fdleak.h` likely participates in testsuite leak/noise handling, while the stdout/stderr behavior is consumed by expected-output comparisons.

**Risks:** The test mutates process resource limits and opens many file descriptors, so extremely low or unusual initial limits can make behavior noisy. Kernel/libc differences around exact errno values are possible; this 64-bit variant expects Linux-like `EINVAL` for soft-above-hard. It intentionally leaves many descriptors open until process exit.

**Test/build signals:** A passing test exits `0`, with no unexpected diagnostic output except platform-accepted failures. Build requires the 64-bit rlimit symbols. Runtime failures show as perror output, explicit stderr messages about wrong errno/limits, or a final `open()` succeeding when `EMFILE` was expected.
