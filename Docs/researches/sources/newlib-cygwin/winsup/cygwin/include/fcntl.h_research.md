# Research: sources/newlib-cygwin/winsup/cygwin/include/fcntl.h

## Purpose
Extends standard file-control declarations with Cygwin lock modes, advisory allocation APIs, and Linux-compatible `fallocate` flags.

## Important APIs/Data Structures
Important declarations include functions `posix_fadvise`, `posix_fallocate`, `fallocate`; structs none declared; typedefs none declared; and macros/constants `O_NDELAY`, `F_WAIT`, `F_FLOCK`, `F_POSIX`, `F_OFD`, `F_LCK_MANDATORY`, `O_TTY_INIT`, `POSIX_FADV_NORMAL`, `POSIX_FADV_SEQUENTIAL`, `POSIX_FADV_RANDOM`, `POSIX_FADV_WILLNEED`, `POSIX_FADV_DONTNEED`, `POSIX_FADV_NOREUSE`, `FALLOC_FL_PUNCH_HOLE`, `FALLOC_FL_ZERO_RANGE`, `FALLOC_FL_UNSHARE_RANGE`, `FALLOC_FL_COLLAPSE_RANGE`, `FALLOC_FL_INSERT_RANGE`, and 3 more. The header role is public C/POSIX compatibility include, C/C++ linkage guarded declarations, function prototype provider, large macro constant namespace.

## Control Flow
At compile time, the include path enters through the `_FCNTL_H` guard; then imports `sys/cdefs.h`, `sys/fcntl.h` before exposing local declarations; conditional blocks gate declarations on `_FCNTL_H`, `__INSIDE_CYGWIN__`, `__GNU_VISIBLE`; consumer control flow is external: callers allocate any required structures, invoke the declared API, and interpret returned status values or filled buffers.

## Dependencies
direct includes: `sys/cdefs.h`, `sys/fcntl.h`.

## Integration Points
Integrates with filesystem, device, and descriptor-facing libc entry points where user code needs stable constants or structure layouts for syscalls and ioctls.

## Risks
macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds; ioctl and flag values are externally visible kernel/runtime contracts.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; link callers against the Cygwin/Newlib runtime implementations for the declared functions; preprocessor tests should confirm important constants remain available with expected values.
