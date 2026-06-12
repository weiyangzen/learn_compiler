# Research: sources/valgrind/coregrind/pub_core_inner.h

## Purpose
Exposes utilities for running an inner Valgrind under an outer Valgrind.

## Important APIs/Data Structures
No local declarations are present; it includes `libvex_inner.h`, whose contract defines the actual inner-running utilities.

## Control Flow
No control flow exists in this header. Runtime behavior is defined by the included VEX inner support.

## Dependencies
Depends on `libvex_inner.h`.

## Integration Points
Used where core code needs to cooperate with self-hosting or nested Valgrind execution.

## Risks
Inner/outer support is sensitive to environment naming and instrumentation recursion; this header itself is only the include boundary.

## Test/Build Signals
Self-hosting tests are the relevant signal. Build failures indicate VEX inner support include incompatibility.
