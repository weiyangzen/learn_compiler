# Research: sources/musl/include/dirent.h

## Purpose
This public musl header exposes the libc/POSIX interface for `dirent.h`. It provides user-visible declarations, feature-test controlled aliases, constants, and type requests that downstream application code includes directly.

## Important APIs/Data Structures
- Includes: `features.h`, `bits/alltypes.h`, `bits/dirent.h`.
- Macros/constants: `_DIRENT_H`, `__NEED_ino_t`, `__NEED_off_t`, `__NEED_size_t`, `__NEED_ssize_t`, `d_fileno`, `DT_UNKNOWN`, `DT_FIFO`, `DT_CHR`, `DT_DIR`, `DT_BLK`, `DT_REG`, `DT_LNK`, `DT_SOCK`, `DT_WHT`, `IFTODT`, `DTTOIF`, `dirent64`; plus 8 more..
- Typedefs: `reclen_t`, `DIR`.
- Struct references/definitions: `posix_dent`, `__dirstream`, `dirent`.
- Functions or prototypes: `closedir`, `readdir_r`, `rewinddir`, `dirfd`, `posix_getdents`, `alphasort`, `scandir`, `seekdir`, `telldir`, `getdents`, `versionsort`.

## Control Flow
- There is little or no standalone runtime control flow; the file is consumed at preprocessing/compilation time.
- Conditional macros and feature-test guards select which constants, aliases, and declarations become visible to including translation units.
- Any inline helpers execute only when generic musl code includes this header and calls them.

## Dependencies
- Direct include dependencies are `features.h`, `bits/alltypes.h`, `bits/dirent.h`.
- It depends on musl internal type-selection headers through `bits/alltypes.h` requests and on feature-test macros from the including translation unit.

## Integration Points
- Installed as part of the public include tree and consumed by application code as well as musl source files needing the same public API contracts.

## Risks
- Public header changes risk source or binary compatibility regressions for applications and for musl internals compiled against these declarations.
- Macro names and feature-test conditions must avoid exposing nonstandard interfaces in the wrong namespace.

## Additional Notes
- The local scan found 26 distinct macro names; this is a strong indication the file is ABI/namespace sensitive.
- The local scan found callable/prototype names such as `closedir`, `readdir_r`, `rewinddir`, `dirfd`, `posix_getdents`, `alphasort`, `scandir`, `seekdir`; plus 3 more., which are the main review anchors.
- Structure names referenced here include `posix_dent`, `__dirstream`, `dirent`; layout-sensitive consumers should be checked before changing fields.

## Test/Build Signals
- Build signal: compile small translation units including this header under relevant feature-test macro combinations.
- Compatibility signal: check exposed prototypes/types/macros against expected POSIX, BSD, GNU, or historical libc namespace rules for this header.
