# Research: sources/valgrind/none/tests/arm/Makefile.am

## Purpose
This Automake fragment defines the ARM none-tool test programs, expected-output artifacts, helper scripts, and architecture-specific compiler flags for ARM/Thumb instruction regression tests.

## Important APIs/Data Structures
Key Automake variables are `dist_noinst_SCRIPTS`, `EXTRA_DIST`, `check_PROGRAMS`, `AM_CFLAGS`, `AM_CXXFLAGS`, and `AM_CCASFLAGS`. Per-program variables such as `v6intARM_CFLAGS`, `v8crypto_a_CFLAGS`, `intdiv_CFLAGS`, `ldrt_CFLAGS`, and `ldrt_arm_CFLAGS` select CPU, ISA mode, FPU, optimization level, and ARM/Thumb mode.

## Control Flow
Automake consumes this file during build-system generation. The fragment includes shared tool-test rules, declares `filter_stderr` as a distributed script, lists expected outputs and `.vgtest` files, enumerates built test executables, and applies specialized flags per executable.

## Dependencies
The file depends on `$(top_srcdir)/Makefile.tool-tests.am`, configure substitutions such as `@FLAG_M32@`, and a compiler capable of the requested ARM targets and FPU options.

## Integration Points
This is the integration point for all ARM tests in this directory, including `allexec`, `intdiv`, `ldrt`, and `ldrt_arm`. It also controls distribution of expected files for tests beyond this work item.

## Risks
Several tests require exact ISA mode (`-marm` or `-mthumb`) and CPU/FPU selections. Removing `-O0` from large generated tests can cause excessive compiler memory use. Cross-compilation environments may not support every requested flag.

## Test/Build Signals
Successful `make check` integration builds the listed programs with their specialized flags and installs/distributes the listed expectation files. Flag errors are usually caught at compile time.
