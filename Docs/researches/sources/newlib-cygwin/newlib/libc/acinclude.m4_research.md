# Research: sources/newlib-cygwin/newlib/libc/acinclude.m4

## Purpose
This m4 include defines libc-level Automake conditionals for optional directories, machine/sys subdirectories, long double support, iconv enablement, and target-specific headers.

## Important APIs/Data Structures
Important interfaces are AM_CONDITIONAL names such as HAVE_SIGNAL_DIR, HAVE_LIBC_SYS_*, HAVE_LIBC_MACHINE_*, ENABLE_NEWLIB_ICONV, HAVE_FPMATH_H, HAVE_LONG_DOUBLE, and MACH_ADD_SETJMP.

## Control Flow
The file declares simple conditionals for configured directory variables, iterates known sys and machine names with m4_foreach_w, includes selected machine acinclude fragments unconditionally, checks aarch64 Windows host cases, and probes _fpmath.h availability by file presence.

## Dependencies
It depends on machine_dir, sys_dir, host, newlib_iconv, mach_add_setjmp, Autoconf type checks, and local machine acinclude fragments.

## Integration Points
configure.ac includes this file so libc subdirectory Makefile fragments can use the conditionals regardless of selected target. It bridges target tuple selection to Automake build inclusion.

## Risks
The machine/sys lists must stay synchronized with actual directory names; missing entries prevent conditionals from ever becoming true. HAVE_FPMATH_H uses a source-tree file check that can vary with out-of-tree builds and target naming.

## Test/Build Signals
Build signals are generated Makefile conditionals, AC_TYPE_LONG_DOUBLE results, and target builds selecting only the expected sys/machine sources.
