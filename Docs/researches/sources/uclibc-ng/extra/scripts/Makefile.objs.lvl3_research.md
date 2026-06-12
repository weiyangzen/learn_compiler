# Research: sources/uclibc-ng/extra/scripts/Makefile.objs.lvl3

## Purpose
This template builds object directories located three levels below the source root.

## Important APIs/Data Structures
It defines `top_srcdir=../../../`, `top_builddir=../../../`, `all: objs`, `and includes Rules.mak`, `local Makefile.in`, `and Makerules`.

## Control Flow
Make loads global build variables, local object definitions, and shared object rules; the default target is `objs`.

## Dependencies
Correct operation depends on exact three-level directory depth and a sibling `Makefile.in`.

## Integration Points
`create_makefiles.sh` installs it for directories matched by `*/*/*/Makefile.in`.

## Risks
The template has no guards against being copied to a wrong depth, which would make include paths invalid.

## Test/Build Signals
The generated makefile should parse without missing includes and build local object prerequisites.
