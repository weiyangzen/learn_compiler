# Research: sources/nasm/include/bytesex.h

## Purpose
`bytesex.h` centralizes endian conversion and unaligned little-endian memory access helpers used throughout NASM for decoding and emitting binary data.

## Important APIs/Data Structures
- Fallback `htole16/32/64()` and `le16/32/64toh()` implementations are provided when the platform lacks them.
- `getu8/16/32/64` and `setu8/16/32/64` read/write unaligned little-endian integer values.
- Signed aliases `gets*` and `sets*` cast through the unsigned helpers.
- `WRITECHAR`, `WRITESHORT`, `WRITELONG`, `WRITEDLONG`, and `WRITEADDR` write little-endian values and advance a pointer.

## Control Flow
Most behavior is selected at compile time. Fast direct dereference macros are used on `X86_MEMORY`; packed structs, MSVC `_unaligned`, or byte-by-byte fallback implementations are used elsewhere. Endian conversion similarly selects native, system, byte-swap, or manual implementations.

## Dependencies
It includes `compiler.h`, which supplies configuration macros, integer types, endian detection, `X86_MEMORY`, and fallback `mempcpy`.

## Integration Points
The disassembler uses `getu*`/`gets*` to decode immediates, ModRM-related displacements, VEX/EVEX prefixes, and sync offsets. Output modules and binary writers use the WRITE macros for target object formats.

## Risks
The distinction between little-endian CPU and safe unaligned access is critical; `X86_MEMORY` intentionally means both. Platform-specific branches must compile cleanly under GCC, MSVC, and unknown compilers. A typo in fallback conversion would corrupt all binary decoding/emission.

## Test/Build Signals
Builds on little-endian x86, big-endian, strict-alignment, GCC packed, and MSVC targets are the main signals. Unit tests should read/write known byte sequences at unaligned addresses for all supported widths.
