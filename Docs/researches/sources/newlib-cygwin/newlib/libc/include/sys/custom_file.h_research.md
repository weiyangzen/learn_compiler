# Research: sources/newlib-cygwin/newlib/libc/include/sys/custom_file.h

## Purpose
This placeholder marks that a target selected `__CUSTOM_FILE_IO__` but did not provide a system-specific `custom_file.h`. It is a deliberate build-time failure point, not a usable public API header.

## Important APIs/Data Structures
There are no usable declarations. The only directive is `#error System-specific custom_file.h is missing.`, which forces the port to supply a replacement defining its custom file/stdio representation.

## Control Flow
The only control flow is preprocessing termination via `#error`. If this file is reached, compilation stops immediately.

## Dependencies
It has no includes. Its dependency is architectural: `sys/reent.h` includes `sys/custom_file.h` when `__CUSTOM_FILE_IO__` is defined.

## Integration Points
The integration point is Newlib's custom stdio path for targets such as those that cannot or do not want to use the default `__sFILE` layout. A real system port should override this file in the target-specific include tree.

## Risks
If `__CUSTOM_FILE_IO__` is enabled without an override, any stdio or reentrancy build will fail. Conversely, a replacement with an incompatible `__FILE`/`FILE` layout can break `struct _reent`, locking, and stdio functions.

## Test/Build Signals
The expected signal for the generic header is a hard compile failure when directly included. A target enabling custom file I/O should prove that its override is found earlier in the include path and that stdio/reent translation units compile with the custom file type.
