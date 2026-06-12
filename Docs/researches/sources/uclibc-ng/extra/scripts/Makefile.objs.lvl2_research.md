# Research: sources/uclibc-ng/extra/scripts/Makefile.objs.lvl2

## Purpose
This template builds object directories located two levels below the uClibc source root.

## Important APIs/Data Structures
It sets `top_srcdir=../../`, `top_builddir=../../`, `declares all: objs`, `and includes top-level Rules.mak`, `local Makefile.in`, `and top-level Makerules`.

## Control Flow
The default make target delegates to shared object-building rules after local `Makefile.in` contributes object lists and flags.

## Dependencies
It requires correct two-level placement and a local `Makefile.in`.

## Integration Points
`create_makefiles.sh` copies it for `*/*/Makefile.in` paths before more specific `ldso` and `libpthread` library templates overwrite selected directories.

## Risks
Wrong target class or wrong depth can make the build omit libraries or fail include resolution.

## Test/Build Signals
`make all` should resolve to `objs` and compile local object lists using shared rules.
