# Research: sources/uclibc-ng/extra/scripts/Makefile.libs.lvl2

## Purpose
This template builds selected library directories two levels below the uClibc source root.

## Important APIs/Data Structures
It sets `top_srcdir=../../`, `top_builddir=../../`, `includes Rules.mak`, `sets all: libs`, `and includes local Makefile.in plus shared Makerules`.

## Control Flow
Make processing mirrors other library templates, but with two-level relative paths.

## Dependencies
The generated directory must contain `Makefile.in` and be two levels below a root with `Rules.mak` and `Makerules`.

## Integration Points
`create_makefiles.sh` uses this for paths such as `ldso/*/Makefile.in` and `libpthread/*/Makefile.in`, overriding earlier generic object-template choices.

## Risks
This file is intentionally not used for every two-level directory. Applying it to object-only directories could invoke the wrong target class.

## Test/Build Signals
Successful parsing and execution of the `libs` target from affected `ldso` or `libpthread` subdirectories is the expected signal.
