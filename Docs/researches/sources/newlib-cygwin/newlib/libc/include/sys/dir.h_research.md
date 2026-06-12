# Research: sources/newlib-cygwin/newlib/libc/include/sys/dir.h

## Purpose
This compatibility header preserves the historical BSD `<sys/dir.h>` entry point by forwarding to POSIX `<dirent.h>` and aliasing `direct` to `dirent`.

## Important APIs/Data Structures
The only exported compatibility macro is `#define direct dirent`. All actual directory structures and functions come from `<dirent.h>`.

## Control Flow
Preprocessor control is limited to the include guard, the `dirent.h` include, and the alias macro.

## Dependencies
It depends entirely on `<dirent.h>` being available for the target. In this Newlib tree, `<dirent.h>` may include `sys/dirent.h`, which can be overridden by target directories.

## Integration Points
Legacy BSD source that references `struct direct` or includes `<sys/dir.h>` integrates through this header without changing to `struct dirent`.

## Risks
If the target lacks `dirent.h` support, including this header will route to the unsupported `sys/dirent.h` path and fail. The macro alias can surprise code that has its own `direct` identifier.

## Test/Build Signals
A compile test should include `<sys/dir.h>` and declare `struct direct *` on targets with directory support. Unsupported targets should fail clearly through the underlying directory header rather than producing partial declarations.
