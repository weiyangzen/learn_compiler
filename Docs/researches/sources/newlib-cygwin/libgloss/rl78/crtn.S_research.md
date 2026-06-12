# Research: sources/newlib-cygwin/libgloss/rl78/crtn.S

## Purpose
Terminates RL78 init/fini assembly sections started by the startup objects.

## Important APIs/Data Structures
Exports `__rl78_init_end` and `__rl78_fini_end` markers.

## Control Flow
There is no independent runtime flow; the markers delimit init/fini code regions for linker/runtime traversal.

## Dependencies
Depends on `crt0.S`/`gcrt0.S` section layout and the RL78 linker script.

## Integration Points
Built as `crtn.o` and linked after startup/runtime sections.

## Risks
Missing or misplaced end markers can make init/fini traversal run past valid code.

## Test/Build Signals
Link success with `crt0.o`/`crtn.o` and constructor/destructor smoke tests validate it.
