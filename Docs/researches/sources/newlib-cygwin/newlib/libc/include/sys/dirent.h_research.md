# Research: sources/newlib-cygwin/newlib/libc/include/sys/dirent.h

## Purpose
This is the generic unsupported fallback for `<sys/dirent.h>`. It exists so targets without directory support fail explicitly instead of exposing an incomplete `struct dirent` ABI.

## Important APIs/Data Structures
No valid APIs or structures are exported. The header enters C++ linkage mode and then emits `#error "<dirent.h> not supported"`.

## Control Flow
The only meaningful control flow is preprocessor failure. Target-specific libc directories are expected to override this file when directory support exists.

## Dependencies
There are no include dependencies. Its effective dependency is the include-path override mechanism used by Newlib's per-system ports.

## Integration Points
`<dirent.h>` and compatibility `<sys/dir.h>` may reach this file on unsupported targets. Supported targets integrate by replacing it with a real system-specific `sys/dirent.h`.

## Risks
Unexpected inclusion indicates an include-path or port configuration problem. Adding partial declarations here would be risky because directory entry layout and directory stream semantics are system-specific.

## Test/Build Signals
For unsupported targets, compiling code that includes `<dirent.h>` should fail with this explicit error. For supported targets, tests should verify the target-specific override is selected and that `opendir`, `readdir`, and `closedir` declarations match the implementation ABI.
