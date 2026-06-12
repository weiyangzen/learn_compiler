# Research: sources/newlib-cygwin/libgloss/mep/crt0.S

## Purpose
Non-simulator MeP startup wrapper.

## Important APIs/Data Structures
Defines `NOSIM` and includes or shares the common simulator startup body.

## Control Flow
Builds the common MeP startup with simulator exit traps disabled, so `_exit` falls into a local loop instead of issuing simulator syscall exit.

## Dependencies
Depends on `sim-crt0.S` common implementation and MeP assembler preprocessing.

## Integration Points
Used as the normal MeP `crt0.o` entry for hardware/no-simulator links.

## Risks
Because behavior is selected by preprocessor macro, accidental omission of `NOSIM` changes exit semantics. Hardware vector setup still follows the common startup logic unless additional macros disable it.

## Test/Build Signals
Hardware/non-sim builds should assemble `crt0.o`; returning from `main` should not issue simulator trap exit.
