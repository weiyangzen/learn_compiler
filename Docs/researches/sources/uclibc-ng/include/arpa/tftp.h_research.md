# Research: sources/uclibc-ng/include/arpa/tftp.h

## Purpose
This header defines Trivial File Transfer Protocol packet constants and the legacy packet header layout.

## Important APIs/Data Structures
It defines `SEGSIZE`, `opcodes RRQ`, `WRQ`, `DATA`, `ACK`, `ERROR`, `packed struct tftphdr`, `field aliases th_block`, `th_code`, `th_stuff`, `th_msg`, and TFTP error codes.

## Control Flow
There is no runtime flow; the packed structure and macros define packet interpretation.

## Dependencies
It depends on compiler support for `__attribute__((packed))`.

## Integration Points
TFTP implementations can cast or copy packet buffers using this layout and symbolic opcodes.

## Risks
Network byte order conversion is not handled by the structure. Flexible trailing arrays are represented as one-byte arrays, so callers must size buffers manually.

## Test/Build Signals
Compile packet code using `struct tftphdr`; runtime tests should validate opcode/block conversion with `htons`/`ntohs`.
