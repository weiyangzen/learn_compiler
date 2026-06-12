# Research: sources/newlib-cygwin/newlib/libc/include/ssp/unistd.h

## Purpose
This header fortifies unistd functions that write into caller-supplied buffers.

## Important APIs/data structures
It wraps `confstr`, `getcwd`, `getdomainname`, `getgroups`, `gethostname`, `getlogin_r`, `pread`, `read`, `readlink`, `readlinkat`, and `ttyname_r` according to feature visibility.

## Control flow
When fortify is enabled, redirect macros check buffer size before forwarding. Some wrappers skip checks for nullable output buffers, such as `getcwd` with a null buffer.

## Dependencies
It includes `<ssp/ssp.h>` and assumes types such as `gid_t`, `off_t`, `ssize_t`, and `_READ_WRITE_RETURN_TYPE` are visible from `<unistd.h>`.

## Integration points
`unistd.h` includes this file under fortify, protecting common filesystem and process-environment reads.

## Risks
Some APIs return variable-length data without null termination guarantees, especially `readlink`; wrappers must check raw buffer length rather than string length. Feature visibility must avoid wrapping unavailable symbols.

## Test/build signals
Fortify tests should exercise fixed-size buffers for `read`, `readlink`, `getcwd`, and `getgroups`, including too-small and sufficient destinations.
