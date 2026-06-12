# Research: sources/yasm/Mkfiles/Makefile.dj

## Purpose
This ultra-flat makefile builds Yasm with DJGPP or Cygwin without running configure, mainly for simple non-development builds.

## Important APIs/Data Structures
Important variables include `CFLAGS`, `CC`, `BUILDCC`, object lists for libyasm, modules, frontends, and generated helper tools, plus targets for `yasm`, `ytasm`, `vsyasm`, `genstring`, `genmacro`, `genversion`, `re2c`, `genperf`, and generated C sources.

## Control Flow
The default `all` target builds the three frontends. The makefile first builds generator tools, uses them to create embedded license/version/macro/parser/perfect-hash sources, compiles `.c` to `.o`, then links each frontend against libyasm and module objects.

## Dependencies
Depends on GNU-ish make behavior, GCC/DJGPP or Cygwin, checked-in source layout, `Mkfiles/dj/config.h`, and generated Yasm tools.

## Integration Points
Provides a configure-free build path parallel to Autotools and CMake, integrating many Yasm modules manually through explicit object lists.

## Risks
No header dependencies are tracked, so incremental builds can be stale. The object list can drift from canonical build files. It lacks full clean/dist/development support.

## Test/Build Signals
The build signal is `make -f Mkfiles/Makefile.dj` producing `yasm`, `ytasm`, and `vsyasm`.
