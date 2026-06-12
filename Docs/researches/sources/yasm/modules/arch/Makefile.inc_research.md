# Research: sources/yasm/modules/arch/Makefile.inc

## Purpose
Automake include fragment for architecture modules and architecture manual page generation.

## Important APIs/Data Structures
Adds x86 and lc3b fragments to `EXTRA_DIST`, includes both, declares `yasm_arch.7`, and conditionally generates it from `modules/arch/yasm_arch.xml` with `xmlto`.

## Control Flow
Automake includes child fragments, adds the manpage to installable manuals, and runs the XML conversion rule when `BUILD_MAN` is enabled.

## Dependencies
Depends on child module fragments, `XMLTO`, `BUILD_MAN`, and `modules/arch/yasm_arch.xml`.

## Integration Points
Integrates architecture modules and their documentation into the automake build.

## Risks
Risk is documentation generation failure when `xmlto` or XML source is missing, or fragment drift between CMake and Automake.

## Test/Build Signals
Build signal is successful inclusion of architecture sources and optional `yasm_arch.7` generation.
