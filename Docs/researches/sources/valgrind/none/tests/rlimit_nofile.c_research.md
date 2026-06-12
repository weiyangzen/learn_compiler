# Research: sources/valgrind/none/tests/rlimit_nofile.c

**Purpose:** This file tests the regular `getrlimit()`/`setrlimit()` path for `RLIMIT_NOFILE`, including invalid limit updates, lowering the soft descriptor limit, and descriptor exhaustion semantics.

**Important APIs/data structures:** It uses `struct rlimit`, `getrlimit`, `setrlimit`, `open`, `errno`, and `exit`. It includes `config.h` to distinguish `VGO_freebsd` behavior and `fdleak.h` for testsuite integration.

**Control flow:** `main()` fetches the original no-file limit, chooses the expected errno for setting `rlim_cur > rlim_max` (`EPERM` on FreeBSD, `EINVAL` elsewhere), verifies that invalid soft and hard limit changes fail, lowers `rlim_cur` to half, checks the result with `getrlimit()`, opens `/dev/null` up to the adjusted limit minus the standard descriptors, and verifies one more open fails with `EMFILE`.

**Dependencies:** The test depends on POSIX resource-limit and file APIs, `/dev/null`, and platform configuration macros. It includes `<sys/time.h>` for older resource-header requirements.

**Integration points:** It is a Valgrind `none` syscall test whose observable behavior is primarily stderr on failures. The platform conditional documents a testsuite contract difference between FreeBSD and other targets.

**Risks:** It changes the process file descriptor limit, so assumptions about initial limits matter. If the original soft limit is very small, subtracting three descriptors can be fragile. Libc/kernel differences in errno handling are already partly accounted for, but other platforms may still diverge. A removed NULL-pointer `setrlimit` check is documented because newer glibc behavior is not stable.

**Test/build signals:** A passing run exits `0` and reaches `EMFILE` on the final open. Failures are explicit messages about wrong errno, wrong returned resource-limit values, unexpected successful opens, or perror diagnostics.
