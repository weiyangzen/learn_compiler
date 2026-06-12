# Research: sources/uclibc-ng/include/sys/bitypes.h

## Purpose

`sys/bitypes.h` is a compatibility shim stating that uClibc-ng's `<sys/types.h>` already defines the necessary bit-sized types.

## Important APIs and Data Structures

It declares no local APIs or structures. All types come from the included `<sys/types.h>`.

## Control Flow

Control flow is a single include of `<sys/types.h>` with no include guard in this small shim.

## Dependencies

The dependency is `<sys/types.h>`.

## Integration Points

It integrates with legacy source that includes `<sys/bitypes.h>` expecting BSD-style integer typedef availability.

## Risks

Risks are minimal but depend on `<sys/types.h>` providing every type old consumers expect; the absence of a local include guard is acceptable only because the included target header must be guarded.

## Test and Build Signals

Signals are include-only compile tests and building legacy consumers that reference the expected bit-sized typedefs after including this shim.
