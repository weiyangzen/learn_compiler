# Research: sources/valgrind/coregrind/pub_core_dispatch_asm.h

## Purpose
Defines dispatcher return-code constants shared with assembly dispatchers and scheduler code.

## Important APIs/Data Structures
Includes VEX TRC constants and defines Valgrind-specific codes: boring continuation, fast-cache miss, counter zero, fault signal, invariant failure, and chain-to-entry requests.

## Control Flow
Translated or dispatcher assembly returns these numeric codes to C scheduler logic, which decides the next action.

## Dependencies
Depends on `libvex_trc_values.h`.

## Integration Points
Used by architecture-specific dispatcher assembly, `pub_core_dispatch.h`, and scheduler handling of translation exits.

## Risks
Numeric collisions with VEX return codes would corrupt scheduler decisions. Assembly may depend on exact values and historical oddness assumptions.

## Test/Build Signals
Architecture dispatcher builds and inner-loop runtime tests are key. Tests should hit each TRC category and verify scheduler interpretation.
