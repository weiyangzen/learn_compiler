# Research: sources/newlib-cygwin/newlib/libc/include/sys/fcntl.h

## Purpose
This header is a thin compatibility wrapper for Newlib's default `fcntl` declarations and constants. It reserves the `<sys/fcntl.h>` include guard and delegates the actual surface to `sys/_default_fcntl.h`.

## Important APIs/Data Structures
No direct APIs are declared in this file. The delegated header is expected to provide `open`, `fcntl`, `O_*`, `F_*`, file locking structures, and related mode constants as appropriate.

## Control Flow
The only control flow is the include guard and direct include of `sys/_default_fcntl.h`.

## Dependencies
It depends entirely on `sys/_default_fcntl.h`, which is outside this work item. The wrapper itself has no runtime or type dependencies.

## Integration Points
Code including `<sys/fcntl.h>` instead of `<fcntl.h>` reaches the same default Newlib fcntl contract through this wrapper.

## Risks
Because this file defines `_SYS_FCNTL_H_` before including the delegate, guard interactions matter. If `sys/_default_fcntl.h` expects a different include state, declarations could be skipped.

## Test/Build Signals
A compile signal is successful inclusion of `<sys/fcntl.h>` and `<fcntl.h>` in either order. Functional build tests should verify open/fcntl constants and prototypes come from the delegated header.
