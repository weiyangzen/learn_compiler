# Research: sources/newlib-cygwin/libgloss/microblaze/pgcrtinit.S

## Purpose
Profiling-enabled MicroBlaze CRT initializer.

## Important APIs/Data Structures
Exports `_crtinit` and follows the common BSS/init/main/fini structure with profiling additions.

## Control Flow
Clears BSS, initializes program/language runtime, invokes profiling setup as required, calls `main`, then performs fini and cleanup.

## Dependencies
Depends on linker BSS symbols, `_program_init`, `__init`, `main`, `__fini`, `_program_clean`, and profiling runtime symbols.

## Integration Points
Used by profiling CRT variants instead of plain `crtinit.S`.

## Risks
Profiling hooks can alter startup order or require extra runtime symbols. Same BSS alignment risks as `crtinit.S`.

## Test/Build Signals
Profiling builds should link and produce expected profiling data while preserving normal `main` execution.
