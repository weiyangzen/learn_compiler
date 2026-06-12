# Research: sources/yasm/libyasm/md5.c

## Purpose

`md5.c` implements the MD5 message-digest algorithm for libyasm under `yasm_md5_*` names.

## Important APIs/Data Structures

The public functions are `yasm_md5_init()`, `yasm_md5_update()`, `yasm_md5_final()`, and `yasm_md5_transform()`. Helpers `getu32()` and `putu32()` perform little-endian byte conversion independent of host endianness. The implementation uses an in-context bit count, 64-byte block buffer, and four-word digest state.

## Control Flow

Initialization sets RFC MD5 constants and zeroes bit counts. Update adjusts the 64-bit bit count, fills any partial block, transforms full 64-byte blocks, and buffers trailing bytes. Final appends MD5 padding and length, transforms the final block, writes the 16-byte digest, and clears the context.

## Dependencies

The file includes `util.h` and `md5.h`, using standard memory/string helpers made available through utility headers. A `TEST` block can build a simple command-line checksum program.

## Integration Points

Consumers can hash arbitrary byte streams through the context API. The names avoid conflicts with system MD5 libraries.

## Risks

MD5 is not cryptographically safe for adversarial collision resistance; this implementation should only be used for legacy checksums or non-security identifiers. The code masks arithmetic to 32 bits but stores words in `unsigned long`, so regression tests on 64-bit and unusual platforms remain important.

## Test and Build Signals

Useful signals are RFC 1321 digest vectors, chunked versus one-shot update equivalence, and successful builds with or without an alternate assembly `yasm_md5_transform()` when `ASM_MD5` is defined.
