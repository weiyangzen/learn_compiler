# Research: sources/newlib-cygwin/libgloss/mep/sim-crtn.S

## Purpose
MeP simulator CRT epilogue fragment for init/fini sections.

## Important APIs/Data Structures
Completes `.init` and `.fini` functions started by `sim-crt0.S`.

## Control Flow
Restores saved link register/stack state and returns from constructor/destructor invocation sections.

## Dependencies
Depends on section ordering with `sim-crt0.o` and compiler-emitted init/fini fragments.

## Integration Points
Linked as `crtn.o` or simulator-specific equivalent to make init/fini callable.

## Risks
Wrong link order corrupts constructor/destructor return flow. Simulator and hardware variants must use compatible prologue/epilogue pairs.

## Test/Build Signals
C++ global constructor/destructor tests should run without stack/link corruption.
