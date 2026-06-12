# Research: sources/newlib-cygwin/libgloss/microblaze/_program_clean.S

## Purpose
Default program cleanup hook for MicroBlaze CRT.

## Important APIs/Data Structures
Defines `_program_clean`.

## Control Flow
Called after `__fini` in `_crtinit`; performs default cleanup and returns to CRT.

## Dependencies
Depends on `crtinit.S` call sequence.

## Integration Points
Applications or BSPs can override it to release board resources after `main`.

## Risks
Default no-op cleanup means platform state may persist unless overridden.

## Test/Build Signals
Programs should link even without a board-specific cleanup hook.
