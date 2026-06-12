# Research: sources/newlib-cygwin/newlib/libc/search/hash.h

## Purpose
Defines the internal structures, constants, and page/buffer macros for the Berkeley extensible hash database implementation.

## Important APIs/Data Structures
`ACTION`, `BUFHEAD`, `SEGMENT`, `HASHHDR`, `HTAB`, default sizing constants, overflow-address macros, buffer flag macros, and header field aliases such as `BSIZE` and `MAX_BUCKET`.

## Control Flow
The header establishes memory-resident and disk-resident layout used by hash operations; page accessors, overflow addressing, bitmap helpers, and field aliases are expanded into the implementation files.

## Dependencies
`sys/param.h` for byte order, `stddef.h`, `stdint.h`, and definitions from `db_local.h`/`page.h` in implementation units.

## Integration Points
Shared by `hash.c`, `hash_bigkey.c`, `hash_buf.c`, `hash_page.c`, `hash_func.c`, and `ndbm.c`.

## Risks
The on-disk header layout is compatibility-sensitive. Pointer tag macros use low pointer bits, requiring aligned buffer pointers. Endianness must be known or compilation fails.

## Test/Build Signals
Build signal is the explicit `BYTE_ORDER` check. Tests should exercise hash file creation/opening across endian settings, overflow allocation, cache eviction, and large key/data paths.
