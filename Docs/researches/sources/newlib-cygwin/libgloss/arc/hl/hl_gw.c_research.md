# Research: sources/newlib-cygwin/libgloss/arc/hl/hl_gw.c

## Purpose

`hl_gw.c` implements the low-level ARC hostlink shared-memory gateway used by high-level syscall packets.

## Important APIs and Data Structures

Important data structures are `_hl_hdr`, `_hl_pkt_hdr`, `_hl`, and the global volatile `__HOSTLINK__` symbol. Important APIs are `_hl_payload`, `_hl_iochunk_size`, `_hl_payload_left`, `_hl_send`, `_hl_blockedPeek`, `_hl_recv`, and `_hl_delete`.

## Control Flow

Callers pack data into the payload, then `_hl_send` initializes the packet header and updates `__HOSTLINK__.hdr.target2host_addr` to signal the host. `_hl_blockedPeek` spins until `host2target_addr` changes from `HL_NOADDRESS`, and `_hl_recv` returns the payload pointer for unpacking.

## Dependencies

It depends on `hl_gw.h`, `hl_toolchain.h` attributes, volatile uncached memory semantics, and simulator/debugger recognition of the `__HOSTLINK__` symbol.

## Integration Points

This file is the transport layer beneath `hl_api.c` and every hostlink syscall wrapper.

## Risks

The receive path busy-waits without timeout. Cacheability, alignment, and address width handling, especially ARC64 low-address packing, must match the host implementation.

## Test and Build Signals

Build signals are the exported `__HOSTLINK__` symbol and linked gateway APIs. Runtime signals are host tools observing outgoing packets and writing replies to the expected buffer.
