# Research: sources/uclibc-ng/include/dirent.h

## Purpose
This header declares POSIX directory stream APIs and related BSD/GNU directory helpers.

## Important APIs/Data Structures
It includes `bits/dirent.h for struct dirent`, `declares opaque DIR`, `inode typedefs`, `directory type constants DT_*`, `conversion macros IFTODT/DTTOIF`, `name-length macros _D_EXACT_NAMLEN and _D_ALLOC_NAMLEN`, `and functions including opendir`, `fdopendir`, `closedir`, `readdir`, `readdir64`, `readdir_r`, `rewinddir`, `seekdir`, `telldir`, `dirfd`, `scandir`, `alphasort`, `versionsort`, `and internal __getdents` declarations.

## Control Flow
There is no implementation flow. Preprocessor branches redirect APIs to 64-bit variants under `__USE_FILE_OFFSET64` and expose extensions based on feature-test macros.

## Dependencies
It depends on `<features.h>`, `<bits/types.h>`, `<bits/dirent.h>`, `optional <stddef.h>`, `and POSIX limit headers for MAXNAMLEN`.

## Integration Points
Filesystem traversal code includes this header. Libc directory implementations must provide both public APIs and hidden internal getdents wrappers.

## Risks
`readdir` returns storage overwritten by later calls. `readdir_r` is declared for compatibility but has known sizing pitfalls in broader POSIX history. 64-bit redirection must match implementation symbols.

## Test/Build Signals
Compile traversal code with and without `_FILE_OFFSET_BITS=64`; runtime tests should open a directory, iterate entries, check `dirfd`, and sort with `scandir`.
