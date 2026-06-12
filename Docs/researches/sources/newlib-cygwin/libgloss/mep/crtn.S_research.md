# Research: sources/newlib-cygwin/libgloss/mep/crtn.S

## Purpose
Non-simulator MeP CRT epilogue fragment for `.init` and `.fini`.

## Important APIs/Data Structures
Defines `NOSIM` and shares the common `sim-crtn.S` epilogue structure.

## Control Flow
Completes the `.init` and `.fini` functions by restoring link register state and returning to callers.

## Dependencies
Depends on the prologue emitted in `sim-crt0.S` sections `__invoke_init_section` and `__invoke_fini_section`.

## Integration Points
Linked after init/fini contributions so MeP constructor/destructor invocation has a valid function epilogue.

## Risks
Section ordering is critical; if `crtn.o` is misplaced, init/fini functions can have broken stack/link restoration.

## Test/Build Signals
C++ constructor/destructor smoke tests should call init/fini and return cleanly.
