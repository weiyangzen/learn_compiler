# Research: sources/rust/library/std/src/os/unix/net/ucred.rs

## Purpose
Implements unstable peer credential retrieval for Unix stream sockets on supported Unix platforms.

## Important APIs/Data Structures
`UCred` stores `uid`, `gid`, and optional `pid`. Platform modules provide `peer_cred(&UnixStream) -> io::Result<UCred>` for Linux/Android/Cygwin, BSD-like targets, and Apple targets.

## Control Flow
Linux-style targets call `getsockopt(SOL_SOCKET, SO_PEERCRED)`, validate returned size, and populate uid/gid/pid. BSD-like targets call `getpeereid` and leave `pid` as `None`. Apple targets call `getpeereid`, then `getsockopt(SOL_LOCAL, LOCAL_PEERPID)` to populate pid.

## Dependencies
Depends on `libc` credential types and syscalls, `UnixStream`, `AsRawFd`, and `crate::io`.

## Integration Points
`UnixStream::peer_cred` delegates to this module when cfg-enabled. `UCred` is re-exported by `std::os::unix::net` on supported targets.

## Risks
Credential semantics are OS-specific: PID may be unavailable or retrieved through a second syscall. The Linux path treats wrong return size as an OS error. Any target cfg mismatch can call unavailable libc constants or omit supported mechanisms.

## Test/Build Signals
Sibling tests verify uid/gid equality for socket pairs and pid availability on Linux/Apple. Target matrix builds validate cfg-specific modules.
