# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/dirent.h

## Purpose

`dirent.h` wraps the next system `dirent.h` and defines Cygwin's internal `__DIR` structure used by directory stream operations. It adds a magic cookie and fields for cached names, position, fd, internal state, handles, fhandler pointer, and flags.

## Important APIs and Data Structures

- `#include_next <dirent.h>` imports the public directory definitions.
- `__DIRENT_COOKIE` is the magic value used to identify valid Cygwin directory streams.
- `struct __DIR` stores `__d_cookie`, `dirent *`, cached directory name, telldir/seekdir position, fd, internal integer state, native handle, fhandler pointer, and flags.

## Control Flow

Directory-opening code allocates and initializes `__DIR` with the cookie, fd/fhandler/handle state, and cached path data. `readdir`, `telldir`, `seekdir`, and `closedir` use the structure to track iteration position and validate the directory stream before operating on it.

## Dependencies

The header depends on the public `dirent.h`, Cygwin integer aliases such as `__int32_t`, and fhandler implementations that interpret the opaque `__fh` field.

## Integration Points

It integrates libc directory APIs with Cygwin fhandler-backed directory enumeration and native Windows handles. The cached dirname supports internal path operations during iteration.

## Risks

The structure is internal but shared by directory API implementations, so layout changes must be coordinated. Invalid cookie handling is important for detecting misuse. The opaque handle and fhandler fields require correct ownership transfer at `closedir` to avoid leaks.

## Test and Build Signals

Build signals include successful inclusion after the public `dirent.h`. Runtime signals include correct `opendir`/`readdir`/`telldir`/`seekdir`/`closedir` behavior, invalid stream detection, stable iteration over virtual and real directories, and no fd or handle leaks.
