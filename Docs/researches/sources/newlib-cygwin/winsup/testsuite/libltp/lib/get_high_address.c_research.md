# Research: sources/newlib-cygwin/winsup/testsuite/libltp/lib/get_high_address.c

## Purpose
This small LTP helper returns an address expected to be high enough for memory boundary tests. On Cygwin it reserves one inaccessible page with `VirtualAlloc` and returns an address in the middle of that page; on other platforms it returns the current program break plus an offset.

## Important APIs and Data Structures
- `get_high_address()` is the only exported function and returns `char *`.
- Cygwin path uses `VirtualAlloc(NULL, 4096, MEM_COMMIT, PAGE_NOACCESS)`.
- Non-Cygwin path uses `sbrk(0)` and adds `16384` bytes.
- No local data structures are defined.

## Control Flow
The function is entirely compile-time selected. Under `__CYGWIN__`, it allocates an inaccessible page and returns `base + 2048`. Otherwise it queries the current break and returns a point 16 KiB beyond it.

## Dependencies
- `<unistd.h>` for `sbrk`.
- `<windows.h>` for Cygwin `VirtualAlloc` constants and API.
- Consumers likely come from LTP tests that need an invalid or high user-space pointer.

## Integration Points
The helper hides the platform-specific way of producing a boundary-test address. Cygwin tests get a Windows VM allocation rather than relying on the POSIX heap break, which may not model Cygwin address layout reliably.

## Risks
- The Cygwin branch does not check `VirtualAlloc` failure before pointer arithmetic.
- The allocated inaccessible page is never released, which is acceptable for short-lived tests but not for repeated library-style use.
- Pointer arithmetic on an allocation returned as `void *` depends on implicit conversion through the return expression in old C style.

## Test/Build Signals
- Build requires Windows headers when `__CYGWIN__` is set.
- There is no unit-test block in this file; behavior is indirectly validated by tests that use the returned address to provoke access failures.
