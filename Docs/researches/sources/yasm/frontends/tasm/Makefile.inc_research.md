# Research: sources/yasm/frontends/tasm/Makefile.inc

## Purpose
This Automake fragment adds the TASM-compatible frontend executable `ytasm` to the build.

## Important APIs/Data Structures
It appends `ytasm` to `bin_PROGRAMS`, defines `ytasm_SOURCES` as `frontends/tasm/tasm.c`, `frontends/tasm/tasm-options.c`, and `frontends/tasm/tasm-options.h`, and sets `ytasm_LDADD = libyasm.a $(INTLLIBS)`.

## Control Flow
When included from the frontend aggregator, Automake incorporates the `ytasm` target. Compilation uses the listed sources and headers, then links against the static libyasm archive and gettext internationalization libraries.

## Dependencies
The fragment depends on the root Automake setup, `libyasm.a`, and `$(INTLLIBS)`. Unlike the CMake path, this fragment does not directly list `license.c`; `tasm.c` includes it, so the broader build must make generated license support available.

## Integration Points
This file wires the TASM frontend into `make`, `make install`, and package distribution through `bin_PROGRAMS`. It also depends on common frontend/library headers included by the sources.

## Risks
If generated `license.c` dependencies are only declared in the Yasm fragment, ordering can be fragile in partial or parallel builds. Link behavior is static-library oriented and does not mirror CMake's shared-plugin path.

## Test/Build Signals
`make ytasm` should compile both TASM source files and link against `libyasm.a`. `make install` should install `ytasm` into the configured binary directory.
