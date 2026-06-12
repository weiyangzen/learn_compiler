# Research: sources/uclibc-ng/libc/sysdeps/linux/common-generic/bits/statfs.h

## Purpose
Defines common-generic Linux `struct statfs` and optional `struct statfs64` layouts for `<sys/statfs.h>`.

## Important APIs/Data Structures
Primary data structures are `struct statfs` and `struct statfs64`. The internal `__field64` macro chooses whether block and file counters are exposed as native-width or 64-bit fields. Feature macros `_STATFS_F_NAMELEN` and `_STATFS_F_FRSIZE` advertise member availability.

## Control Flow
Preprocessor control chooses the layout for file-offset mode, word size, and endian order, then undefines `__field64` after constructing the structure.

## Dependencies
Requires inclusion through `<sys/statfs.h> and includes <endian.h>`, `bits/align64bit.h`, `bits/types.h`, `and bits/wordsize.h`.

## Integration Points
Used by `statfs`, `fstatfs`, and large-file variants to present filesystem capacity, name length, fragment size, flags, and filesystem ID to libc callers.

## Risks
The 32-bit endian-specific padding is subtle; a wrong `__field64` expansion changes user ABI and can misread kernel `statfs64` results.

## Test/Build Signals
Build with and without `__USE_FILE_OFFSET64` and `__USE_LARGEFILE64` on 32-bit and 64-bit targets; runtime filesystem-stat tests should check high block counts and field offsets.

