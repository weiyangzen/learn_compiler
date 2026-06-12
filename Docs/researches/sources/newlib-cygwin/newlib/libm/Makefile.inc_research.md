# Research: sources/newlib-cygwin/newlib/libm/Makefile.inc

## Purpose
`libm/Makefile.inc` is the top-level automake include for newlib's math library. It wires documentation generation, selects the base floating-point implementation, and includes common, complex, fenv, test, and machine-specific math source lists.

## Important APIs/Data Structures
The important make variables are `LIBM_CHEWOUT_FILES`, `LIBM_CHAPTERS`, `LIBM_DOCBOOK_OUT_FILES`, `%C%_libm_TEXINFOS`, and `CLEANFILES`. Conditional includes are driven by `NEWLIB_HW_FP`, `HAVE_FPMATH_H`, and `HAVE_LIBM_MACHINE_*`.

## Control Flow
Documentation rules generate `targetdep.tex`, convert chapter texi files to docbook XML, build man pages, and install them. Include order first selects `mathfp` or `math`, then `common`, optional long-double support, `complex`, `fenv`, tests, and finally machine directories. Machine directories are last to allow object overriding.

## Dependencies
The file depends on automake substitution tokens `%D%` and `%C%`, documentation tools such as `TEXI2DOCBOOK`, `xsltproc`, and `xmlto`, and conditionals defined by configure logic.

## Integration Points
This file is the parent include for `libm/common/Makefile.inc`, where many listed source files are registered. It also connects machine-specific directories to the final `libm_a_SOURCES` list and controls whether `ld`, `ld80`, or `ld128` long-double implementations are included.

## Risks
Changing include order can alter integrated documentation ordering or cause machine objects to stop overriding generic objects. Missing documentation tool availability can affect man/XML targets even when library objects build. Conditional mismatches can include the wrong long-double implementation for a target.

## Test/Build Signals
Signals include automake successfully parsing all included `Makefile.inc` files, `make all` building `libm.a`, optional `make man` generating man pages, and machine-specific configurations selecting only their intended includes.
