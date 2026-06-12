# Research: sources/llvm-project/polly/lib/External/isl/imath/Makefile

## Purpose
This Makefile builds the upstream imath arbitrary-precision integer/rational library, examples, tests, optional shared library, documentation, and formatting targets.

## Important APIs/data structures
Important variables include `CC`, `CFLAGS`, `CSFLAGS`, `DFLAGS`, `TARGETS`, `HDRS`, `SRCS`, `OBJS`, `EXAMPLES`, and `LIBS`. Targets include `all`, `objs`, `examples`, `test`, `check`, `gmp-compat-test`, `docker-test`, `libimath.so`, `format`, `doc.md`, `clean`, and `distclean`.

## Control flow
Default `all` builds objects, examples, and tests. Pattern rules compile `.c` to `.o` or `.so`. Examples link against `imath.o`, `imrat.o`, and `iprime.o`. `test` builds `imtest`, `pi`, `bug-swap`, and docs before running `tests/test.sh`. `check` adds GMP compatibility tests. Clean targets remove generated artifacts and recurse into GMP compatibility tests.

## Dependencies
It depends on a C99 compiler, POSIX make/shell utilities, imath source files, test directories, optional Docker, clang-format, yapf, and documentation scripts.

## Integration points
Polly's CMake does not drive this Makefile for normal builds; it directly compiles selected imath sources into `PollyISL`. The Makefile remains useful for upstream imath standalone validation.

## Risks
`-Werror` can break builds on newer compilers. Standalone targets may assume source-tree layout not used by Polly. Optional tools are not guarded beyond target invocation.

## Test/build signals
Strong signals are successful `make check`, `gmp-compat-test`, example builds, and `libimath.so`. Polly-specific signal is that CMake's `PollyISL` target compiles the same core imath sources.
