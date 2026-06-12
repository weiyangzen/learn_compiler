# Research: sources/newlib-cygwin/winsup/cygwin/include/fts.h

## Purpose
Declares the BSD file-tree traversal API, including stream and entry structures, traversal flags, result codes, and accessor functions.

## Important APIs/Data Structures
Important declarations include functions `fts_children`, `fts_close`, `fts_get_clientptr`, `fts_get_stream`, `fts_read`, `fts_set`, `fts_set_clientptr`; structs `_ftsent`, `stat`; typedefs `FTS`, `__struct_ftsent`; and macros/constants `FTS_COMFOLLOW`, `FTS_LOGICAL`, `FTS_NOCHDIR`, `FTS_NOSTAT`, `FTS_PHYSICAL`, `FTS_SEEDOT`, `FTS_XDEV`, `FTS_WHITEOUT`, `FTS_OPTIONMASK`, `FTS_NAMEONLY`, `FTS_STOP`, `fts_number`, `fts_pointer`, `fts_bignum`, `FTS_ROOTPARENTLEVEL`, `FTS_ROOTLEVEL`, `FTS_D`, `FTS_DC`, and 21 more. The header role is public C/POSIX compatibility include, C/C++ linkage guarded declarations, function prototype provider, ABI data-layout provider, large macro constant namespace.

## Control Flow
At compile time, the include path enters through the `_FTS_H_` guard; then imports `sys/cdefs.h` before exposing local declarations; conditional blocks gate declarations on `_FTS_H_`, `__CYGWIN__`; consumer control flow is external: callers allocate any required structures, invoke the declared API, and interpret returned status values or filled buffers.

## Dependencies
direct includes: `sys/cdefs.h`.

## Integration Points
Integrates with filesystem, device, and descriptor-facing libc entry points where user code needs stable constants or structure layouts for syscalls and ioctls.

## Risks
structure and typedef changes can break ABI or binary compatibility; macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; link callers against the Cygwin/Newlib runtime implementations for the declared functions; check `sizeof`, alignment, and field-offset expectations for exported structures on supported architectures; preprocessor tests should confirm important constants remain available with expected values.
