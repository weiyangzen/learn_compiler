# Research: sources/newlib-cygwin/libgloss/sparc_leon/Makefile.inc

## Purpose
This Automake include defines the SPARC LEON bare-metal libraries, startup objects, and installed LEON assembly headers.

## Important APIs/Data Structures
It sets `AM_CPPFLAGS_%C%`, builds `libleonbare.a`, `liblbthread.a`, and `libsmall.a`, installs startup/data objects such as `crt0.o`, `pnpinit.o`, `locore_svt.o`, and `locore_mvt.o`, and conditionally installs headers under `asm-leon`.

## Control Flow
The include contributes long source lists to `multilibtool_LIBRARIES`, `multilibtool_DATA`, and `libobjs_a_SOURCES`. It separates the full bare runtime, lightweight thread library, small atexit library, and startup objects.

## Dependencies
It depends on surrounding Automake variables, LEON source files, common libgloss syscall stubs, and `HAVE_MULTISUBDIR` for header installation behavior.

## Integration Points
This is the build entry for LEON support, connecting AMBA, console, trap, timer, cache, MMU, and thread files into installable libgloss artifacts.

## Risks
The large hand-maintained source lists can drift or duplicate entries, and header installation is conditional on multilib context. Missing any low-level assembly file will surface as link failures in downstream programs.

## Test/Build Signals
Build signals are creation of the three libraries, startup objects, and installed `asm-leon` headers. Runtime validation needs target/simulator boot and basic console/timer/interrupt tests.
