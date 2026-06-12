# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/nodevice.cc

## Purpose
`nodevice.cc` implements the "no such device" fhandler used when a path resolves to a device entry that cannot be opened as a real device. It is intentionally minimal: opening always fails, but it adjusts errno in one special `/dev` path-conversion case.

## Important APIs/Data Structures
- `fhandler_nodevice::open` is the only behavior-bearing method in the file.
- `fhandler_nodevice::fhandler_nodevice` is an empty constructor.
- The handler inspects `pc.error` from path conversion and the requested access mode.

## Control Flow
When `open` is called and `path_conv` did not already record an error, the handler sets `ENXIO`, matching "no such device or address" for a recognized but unavailable device. If `path_conv` produced `EROFS` and the caller requested read-only access, the handler converts that result to `ENOENT`. The comment explains this as a fixup for `/dev` when it is not backed by a real on-disk directory and the requested device file does not exist. In all cases the method returns `0`, indicating open failure in the fhandler convention used here.

## Dependencies
- Cygwin base headers for `winsup.h`, `cygerrno.h`, `path.h`, and `fhandler.h`.
- `path_conv` state through `pc.error`.
- POSIX open access-mode constants such as `O_ACCMODE` and `O_RDONLY`.

## Integration Points
- Device resolution can select this handler when Cygwin recognizes a path as device-like but has no functional device implementation for it.
- The `/dev` read-only `EROFS` to `ENOENT` translation aligns virtual `/dev` behavior with user expectations for missing entries.
- The return value and errno behavior integrate with the generic fhandler open path.

## Risks
- Because the handler always fails open, any path incorrectly assigned to `fhandler_nodevice` becomes inaccessible.
- The special `EROFS` fixup only applies to read-only opens; write cases preserve the original path-conversion error semantics.
- The file has no fallback behavior or diagnostic detail beyond errno.

## Test/Build Signals
- Tests should cover a no-error path producing `ENXIO`.
- Tests should cover virtual `/dev` missing read-only paths producing `ENOENT` when `pc.error` is `EROFS`.
- Tests should cover non-read-only `EROFS` behavior and preexisting path-conversion errors.
- Build requirements are limited to the standard Cygwin fhandler and errno headers.
