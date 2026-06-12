# Research: sources/valgrind/callgrind/tests/Makefile.am

## Purpose
`Makefile.am` defines the Callgrind test directory for Automake. It declares the local test scripts/data distributed with the source tree, the compiled test programs, per-target link requirements, and inherited Valgrind tool-test build rules.

## Important APIs/Data Structures
- `include $(top_srcdir)/Makefile.tool-tests.am` imports common Valgrind test harness rules.
- `dist_noinst_SCRIPTS = filter_stderr` packages the stderr-normalization helper without installing it.
- `EXTRA_DIST` lists `.vgtest`, `.stderr.exp`, `.stdout.exp`, and `.post.exp` fixtures for client-request, annotation, simulator, notpower2 cache, thread, bug, and source-finding tests.
- `check_PROGRAMS = clreq simwork threads` declares the C binaries built for the test suite.
- `AM_CFLAGS` and `AM_CXXFLAGS` append `$(AM_FLAG_M3264_PRI)` for the selected 32/64-bit priority mode.
- `threads_LDADD = -lpthread` supplies the pthread dependency for the thread test.

## Control Flow
Automake processes this file when generating Makefiles for the Callgrind test directory. During `make check`, the shared Valgrind test infrastructure builds `clreq`, `simwork`, and `threads`, then runs the `.vgtest` recipes listed in the broader harness. The expected stdout/stderr/post files listed in `EXTRA_DIST` are used to compare normalized outputs, while `filter_stderr` is available as a per-test filter for volatile Callgrind summaries.

## Dependencies
The file depends on the repository-level Valgrind test harness in `Makefile.tool-tests.am`, Automake conventions for `check_PROGRAMS`, and test fixtures in the same directory. The `threads` target depends on the platform pthread library. The C tests depend on Callgrind client-request headers via relative includes, but this Makefile only declares their build membership.

## Integration Points
- Distribution packaging uses `EXTRA_DIST` and `dist_noinst_SCRIPTS` to include noncompiled fixtures.
- The Valgrind regression runner consumes the `.vgtest` files and expected-output files named here.
- `filter_stderr` integrates with tests that need machine-independent Callgrind stderr output.
- The `simwork`, `clreq`, and `threads` binaries correspond to the C sources in this directory and are referenced by `.vgtest` files.

## Risks
Missing a fixture from `EXTRA_DIST` can pass local in-tree tests but fail source distribution tests. Forgetting `threads_LDADD = -lpthread` breaks the thread binary on systems requiring explicit pthread linkage. Adding a new `.vgtest` without the matching expected output or filter makes regression results unstable. The inherited `AM_FLAG_M3264_PRI` must stay compatible with the C tests and the Valgrind harness's 32/64-bit test selection.

## Test/Build Signals
Successful signals are `make check` building `clreq`, `simwork`, and `threads`, the distributed tarball containing all listed fixtures, and Callgrind `.vgtest` runs finding their expected stderr/stdout/post files. Thread tests should link cleanly with pthreads, and stderr-filtered tests should remain stable across cache configurations, CPU detection differences, and pointer/count variation.
