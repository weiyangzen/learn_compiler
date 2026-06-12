# Research: sources/newlib-cygwin/winsup/cygwin/include/attr/xattr.h

## Purpose
Declares Linux-compatible extended attribute APIs for path, symlink, and file descriptor operations.

## Important APIs/Data Structures
It defines `XATTR_CREATE`, `XATTR_REPLACE`, and `ENOATTR` as `ENODATA` when absent. Prototypes include `getxattr`, `lgetxattr`, `fgetxattr`, `listxattr`, `llistxattr`, `flistxattr`, `setxattr`, `lsetxattr`, `fsetxattr`, `removexattr`, `lremovexattr`, and `fremovexattr`.

## Control Flow
There is no runtime control flow; declarations are wrapped in `_BEGIN_STD_C`/`_END_STD_C`.

## Dependencies
It includes `_ansi.h` and `<sys/errno.h>`. The commented block notes Linux convention that callers include `<sys/types.h>` explicitly for `ssize_t`.

## Integration Points
Applications using Linux xattr APIs include `<attr/xattr.h>`. Implementations elsewhere in Cygwin provide the actual filesystem behavior.

## Risks
Type availability can depend on callers including the expected system type headers. `ENOATTR` aliasing to `ENODATA` must match application expectations.

## Test/Build Signals
Compile tests should include this header with standard xattr call signatures. Runtime tests should cover create-only, replace-only, list, remove, symlink-no-follow, and fd-based xattr operations.
