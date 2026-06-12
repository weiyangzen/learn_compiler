# Research: sources/newlib-cygwin/newlib/libc/include/pwd.h

## Purpose
This header declares password database structures and lookup functions.

## Important APIs/data structures
`struct passwd` contains user name, encrypted password field, UID, GID, GECOS/comment, home directory, and shell. The API includes `getpwuid`, `getpwnam`, reentrant `getpwuid_r` and `getpwnam_r`, enumeration with `getpwent`, `setpwent`, `endpwent`, and `setpassent`. It defines `_PATH_PASSWD` and `_PASSWORD_LEN`.

## Control flow
Declarations are wrapped in C linkage. Some APIs are gated by visibility macros such as POSIX and BSD visibility.

## Dependencies
It includes `<sys/cdefs.h>` and `<sys/types.h>` for linkage attributes and UID/GID types.

## Integration points
User-account lookup code, shells, login utilities, and file-ownership formatting depend on this header. Implementations must read or synthesize records compatible with `_PATH_PASSWD`.

## Risks
Embedded targets may not have `/etc/passwd`; implementations may be stubs. Reentrant function buffer sizing and `struct passwd` pointer lifetime are common compatibility hazards.

## Test/build signals
Compile tests should cover both classic and reentrant lookup functions. Runtime tests should validate lookup by name and UID, enumeration reset behavior, and correct error handling when no password database exists.
