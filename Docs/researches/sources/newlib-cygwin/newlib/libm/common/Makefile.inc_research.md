# Research: sources/newlib-cygwin/newlib/libm/common/Makefile.inc

## Purpose
`libm/common/Makefile.inc` registers the common libm source files for double, float, and long double variants, plus documentation definitions for shared math routines.

## Important APIs/Data Structures
The main variables are `%C%_src` for common double sources, `%C%_fsrc` for float sources, `%C%_lsrc` for long-double sources, `libm_a_CFLAGS_%C%`, `libm_a_SOURCES`, and `LIBM_CHEWOUT_FILES`.

## Control Flow
The make fragment appends double and float source lists to `libm_a_SOURCES` unconditionally. If `HAVE_LONG_DOUBLE` is true, it appends `%C%_lsrc`, which includes the listed long-double wrapper and implementation files. It also appends documentation `.def` files to the global chewout list.

## Dependencies
This file depends on automake variables from the parent libm build and on `HAVE_LONG_DOUBLE` being defined by configure. The listed source paths are expanded relative to `%D%`, the common directory.

## Integration Points
The parent `libm/Makefile.inc` includes this file after selecting `math` or `mathfp`. Machine-specific make fragments included later may override object implementations. The `-fbuiltin -fno-math-errno` flags apply to the common archive objects.

## Risks
Removing a source from the correct list can silently drop a public math symbol. Adding a long-double file to the unconditional lists would break targets without long-double support. The `-fno-math-errno` setting interacts with code that has explicit errno paths through `math_config.h`.

## Test/Build Signals
Signals include `libm_a_SOURCES` containing the expected common objects, `HAVE_LONG_DOUBLE` builds exposing long-double symbols, no duplicate object conflicts after machine includes, and documentation generation finding all listed `.def` files.
