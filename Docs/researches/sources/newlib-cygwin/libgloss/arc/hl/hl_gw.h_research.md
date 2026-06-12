# Research: sources/newlib-cygwin/libgloss/arc/hl/hl_gw.h

## Purpose

`hl_gw.h` declares the low-level hostlink gateway API.

## Important APIs and Data Structures

Exported prototypes are `_hl_payload`, `_hl_iochunk_size`, `_hl_payload_left`, `_hl_send`, `_hl_recv`, and `_hl_delete` using volatile uncached pointer types.

## Control Flow

High-level hostlink code obtains a payload pointer, checks remaining space while packing, sends a completed payload, receives the reply, and can delete the message marker.

## Dependencies

It depends on `<stdint.h>` and `hl_toolchain.h` for `__uncached` annotations.

## Integration Points

This header connects `hl_api.c` to the gateway implementation in `hl_gw.c`.

## Risks

The pointer qualifiers are part of the protocol contract; dropping them can break cache-coherency assumptions on targets that honor uncached attributes.

## Test and Build Signals

Build signals are type-consistent calls between hostlink layers. Runtime signals are the same gateway packet flow validated through `hl_gw.c`.
