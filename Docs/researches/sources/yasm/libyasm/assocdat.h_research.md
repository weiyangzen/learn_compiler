# Research: sources/yasm/libyasm/assocdat.h

## Purpose
`assocdat.h` declares the internal associated-data container API for libyasm. It allows data to be attached and retrieved by callback identity.

## Important APIs/Data Structures
It forward-declares `yasm__assoc_data` and declares `yasm__assoc_data_create`, `yasm__assoc_data_get`, `yasm__assoc_data_add`, `yasm__assoc_data_destroy`, and `yasm__assoc_data_print`. The key type is `yasm_assoc_data_callback`, defined in core libyasm headers.

## Control Flow
The header specifies ownership conventions through annotations: add may create a new container, consumes the previous container pointer, and owns the supplied data; destroy consumes the container. Runtime behavior is implemented in `assocdat.c`.

## Dependencies
It depends on `YASM_LIB_DECL` export decoration and predeclared core types such as `yasm_assoc_data_callback` and `FILE`.

## Integration Points
Internal libyasm modules include this header when they need to attach metadata to core structures without extending public object layouts.

## Risks
The callback pointer is the lookup key, so duplicate callback objects with identical functions are distinct keys. Ownership annotations must be followed to avoid leaks or double frees.

## Test/Build Signals
Header build signal is successful inclusion from library code with export macros configured. Behavioral tests belong with `assocdat.c`.
