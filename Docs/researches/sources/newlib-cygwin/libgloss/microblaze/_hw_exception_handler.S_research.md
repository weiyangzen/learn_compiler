# Research: sources/newlib-cygwin/libgloss/microblaze/_hw_exception_handler.S

## Purpose
Default MicroBlaze hardware exception handler.

## Important APIs/Data Structures
Defines `_hw_exception_handler`.

## Control Flow
Receives hardware exception vector control and takes the default handler action.

## Dependencies
Depends on vector branches in CRT startup variants and MicroBlaze hardware exception semantics.

## Integration Points
Default hook for hardware exceptions unless an application supplies its own handler.

## Risks
Minimal default behavior can mask or hang on real faults. Hardware status clearing is platform-specific.

## Test/Build Signals
Hardware exception vector should link and branch to `_hw_exception_handler`.
