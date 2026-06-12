# Research: sources/yasm/frontends/vsyasm/Makefile.inc

## Purpose
This Automake fragment adds the `vsyasm` executable to the non-CMake build.

## Important APIs/Data Structures
It appends `vsyasm` to `bin_PROGRAMS`, sets sources to `frontends/vsyasm/vsyasm.c`, `frontends/yasm/yasm-options.c`, and `frontends/yasm/yasm-options.h`, declares `$(srcdir)/frontends/vsyasm/vsyasm.c: license.c`, and links `vsyasm_LDADD = libyasm.a $(INTLLIBS)`.

## Control Flow
Automake reads this fragment from the frontend aggregator. The generated Makefile compiles the vsyasm source plus the shared Yasm option parser and ensures `license.c` is generated before `vsyasm.c` is considered.

## Dependencies
It depends on `license.c` generated elsewhere, libyasm static archive, gettext libraries, and the shared Yasm option parser files.

## Integration Points
The fragment connects Visual Studio style frontend behavior to Automake install and distribution workflows. It reuses the regular Yasm parser infrastructure through `yasm-options.c`.

## Risks
The dependency on `license.c` is declared against the source file rather than as an object dependency, which may be sensitive in unusual parallel/incremental builds. It does not define shared-plugin linking.

## Test/Build Signals
`make vsyasm` should build the executable after `license.c` exists. Runtime smoke tests should verify `vsyasm --version`, `-X vc` diagnostics, and output directory flags such as `-o`.
