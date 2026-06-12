# Research: sources/nasm/nasmlib/ilog2.c

## Purpose
Compilation unit for inline/log2 helper definitions from `ilog2.h`, ensuring non-inline symbols or macro-controlled implementation are emitted when needed.

## Important APIs/Data Structures
Defines `ILOG2_C` before including `ilog2.h`. The actual helper APIs are declared/defined in the header rather than this file body.

## Control Flow
There is no runtime control flow in this file; inclusion side effects from `ilog2.h` provide the implementation.

## Dependencies
Depends entirely on `ilog2.h` and its `ILOG2_C` conditional sections.

## Integration Points
Linked into `nasmlib` so users like `raa.c` and `saa.c` can rely on integer log2 helpers.

## Risks
Behavior is opaque unless `ilog2.h` is inspected with this macro set. Removing this unit could cause unresolved symbols on compilers that do not inline all header helpers.

## Test/Build Signals
Build/link tests should catch missing `ilog2_*` symbols. Unit tests belong with `ilog2.h` behavior, not this wrapper.
