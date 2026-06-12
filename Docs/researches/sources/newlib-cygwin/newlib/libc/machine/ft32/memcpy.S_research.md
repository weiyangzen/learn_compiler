# Research: sources/newlib-cygwin/newlib/libc/machine/ft32/memcpy.S

## Purpose
Implements FT32 `memcpy` using the architecture block-copy instruction with chunking for large sizes.

## Important APIs/Data Structures
Exports `memcpy`. Arguments are destination `$r0`, source `$r1`, length `$r2`; `$r3` holds the maximum chunk size `32764`.

## Control Flow
The loop compares the remaining length with the maximum immediate/chunk size. Large copies issue `memcpy.b` for `32764` bytes, advance source and destination, subtract the chunk, and repeat; the final chunk copies the remainder and returns.

## Dependencies
Depends on FT32 assembly syntax and the `memcpy.b` block instruction. It assumes standard FT32 calling convention and return of the original/updated `$r0` as accepted by ABI semantics.

## Integration Points
Built by FT32 `Makefile.inc` as the libc `memcpy` override.

## Risks
Risk is that `$r0` is advanced during large copies; if the ABI expects the original destination in `$r0` on return and `memcpy.b` does not preserve it specially, return value semantics can be wrong. Overlap remains unsupported as normal for `memcpy`.

## Test/Build Signals
Assemble for FT32 and test zero, small, exact-32764, above-32764, and return-pointer cases against generic `memcpy`.
