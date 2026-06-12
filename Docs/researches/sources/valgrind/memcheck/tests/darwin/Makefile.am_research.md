# Research: sources/valgrind/memcheck/tests/darwin/Makefile.am

## Purpose

`sources/valgrind/memcheck/tests/darwin/Makefile.am` is Automake metadata for Darwin-specific Memcheck tests. It declares scripts, distributed expected files, and test binaries so the generated Makefiles know what to build and ship.

## Important APIs and Data Structures

Important build variables include dist_noinst_SCRIPTS, noinst_HEADERS, EXTRA_DIST, check_PROGRAMS, AM_CFLAGS, AM_CXXFLAGS, AM_CCASFLAGS, pth_undocumented_CFLAGS, mkfifo_CFLAGS, scalar_CFLAGS, scalar_nocancel_CFLAGS. The file has 46 lines and is declarative build data, not runtime C control flow.

## Control Flow

Automake reads this fragment during Makefile generation, expands the distribution and test-program lists, and the generated harness later compiles or runs the referenced tests.

## Dependencies

It depends on top-level Valgrind test make fragments such as `Makefile.tool-tests.am`, Automake syntax, and the adjacent source/filter/expected-output files named in the lists.

## Integration Points

It integrates Darwin-specific files into `make check`, release distribution checks, and platform-selective test discovery.

## Risks

The main risk is list drift: missing a source, script, or expected file can make tests disappear locally or fail from release tarballs. Platform guards must match the files listed here.

## Test and Build Signals

Build signals are successful Automake generation, `make check` on the relevant platform, and `make distcheck` verifying every listed artifact is distributed.
