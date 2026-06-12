# Research: sources/make/Makefile.am

## Purpose
Automake input for building, distributing, and regression-testing GNU Make from configured sources.

## Important APIs/data structures
Defines Automake variables such as `SUBDIRS`, `bin_PROGRAMS`, `make_SOURCES`, platform source groups, `make_LDADD`, `AM_CPPFLAGS`, `EXTRA_DIST`, `check-local`, `check-regression`, `MOSTLYCLEANFILES`, and the generated `src/gmk-default.h` rule.

## Control flow
Automake expands this into `Makefile.in`.  Conditional blocks add Guile flags, Windows or POSIX sources, windres resources, and Customs remote-job support.  The test target runs the Perl regression suite and packages failure diagnostics into a tarball.

## Dependencies
Depends on configure substitutions from `configure.ac`, gnulib's `lib/libgnu.a`, gettext, optional Guile, Perl for tests, and Automake conditionals such as `WINDOWSENV`, `HAVE_GUILE`, and `USE_CUSTOMS`.

## Integration points
This is the primary POSIX build orchestration file for GNU Make.  It connects configured feature checks to source selection, generated Guile defaults, distribution contents, and `make check` behavior.

## Risks
Source-list drift can omit platform files from builds or distributions.  The custom regression packaging assumes tar/gzip/perl behavior and may miss failures if test output paths change.

## Test/build signals
`autoreconf`/`configure` should generate a valid Makefile, `make` should build `make`, `make dist` should include listed extras and test scripts, and `make check` should end with the regression pass banner.
