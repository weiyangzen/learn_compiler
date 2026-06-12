# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/fcntl.h

## Purpose
Documents that `bits/fcntl.h` must be supplied by each Linux architecture, while this common copy is only a failing placeholder.

## Important APIs/Data Structures
No usable public API is defined here; the only substantive content is the compile-time error requiring an architecture-provided header.

## Control Flow
Any direct use reaches preprocessing and fails immediately.

## Dependencies
Depends on architecture sysdeps overriding this path in the include search order.

## Integration Points
Protects the build from silently using incomplete generic fcntl constants.

## Risks
If the architecture override is absent or include ordering changes, all `<fcntl.h>` users fail to compile.

## Test/Build Signals
Architecture builds must confirm their own `bits/fcntl.h` is selected before this placeholder.

