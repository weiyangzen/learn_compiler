# Research: sources/newlib-cygwin/libgloss/mep/h_reset.c

## Purpose
Defines a reset handler for MeP hardware initialization.

## Important APIs/Data Structures
Defines `_handler_RESET(void)` in section `.hwinit` and references `_start(void)`.

## Control Flow
On reset, control enters `_handler_RESET`, which transfers to `_start`.

## Dependencies
Depends on linker placement of `.hwinit` and the startup symbol `_start`.

## Integration Points
Hooks hardware reset vector handling into the common C runtime startup.

## Risks
Wrong section placement prevents reset from reaching runtime startup. `_start` must be callable under reset-time register/stack assumptions.

## Test/Build Signals
Reset-vector boot should enter `_start`; link map should show `_handler_RESET` in `.hwinit`.
