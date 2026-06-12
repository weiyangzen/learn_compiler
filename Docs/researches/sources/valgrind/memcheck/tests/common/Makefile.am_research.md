# Research: sources/valgrind/memcheck/tests/common/Makefile.am

## Purpose

`sources/valgrind/memcheck/tests/common/Makefile.am` is Automake metadata for common/shared Memcheck tests. It declares scripts, distributed expected files, and test binaries so the generated Makefiles know what to build and ship.

## Important APIs and Data Structures

Important build variables include EXTRA_DIST. The file has 10 lines and is declarative build data, not runtime C control flow.

## Control Flow

Automake reads this fragment during Makefile generation, expands the distribution and test-program lists, and the generated harness later compiles or runs the referenced tests.

## Dependencies

It depends on top-level Valgrind test make fragments such as `Makefile.tool-tests.am`, Automake syntax, and the adjacent source/filter/expected-output files named in the lists.

## Integration Points

It integrates common/shared files into `make check`, release distribution checks, and platform-selective test discovery.

## Risks

The main risk is list drift: missing a source, script, or expected file can make tests disappear locally or fail from release tarballs. Platform guards must match the files listed here.

## Test and Build Signals

Build signals are successful Automake generation, `make check` on the relevant platform, and `make distcheck` verifying every listed artifact is distributed.
