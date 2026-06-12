# Research: sources/yasm/frontends/Makefile.inc

## Purpose
This Automake include file aggregates frontend-specific Automake fragments. It ensures `yasm`, `tasm`, and `vsyasm` frontend build rules are included in the generated Makefile.

## Important APIs/Data Structures
It appends child fragment paths to `EXTRA_DIST` and includes `frontends/yasm/Makefile.inc`, `frontends/tasm/Makefile.inc`, and `frontends/vsyasm/Makefile.inc`.

## Control Flow
Automake reads this fragment as part of the root makefile generation. Distribution metadata is extended first, then each child include contributes targets, sources, dependencies, and link lines.

## Dependencies
It depends on child `Makefile.inc` files and on Automake variables such as `EXTRA_DIST` being defined by the root build. Child fragments depend on generated `license.c`, `libyasm.a`, and optional gettext/manpage tooling.

## Integration Points
This is the Automake equivalent of `frontends/CMakeLists.txt`. It is the point where frontend executables enter `bin_PROGRAMS` and therefore `make`, `make install`, and `make dist`.

## Risks
The file is small, but missing child fragments break Automake processing. Distribution omissions here can cause release tarballs to miss build fragments even when source builds work from a checkout.

## Test/Build Signals
`autoreconf`, `./configure`, and `make` should generate/build all three frontend programs. `make distcheck` is the strongest signal because it validates `EXTRA_DIST` coverage and child include availability.
