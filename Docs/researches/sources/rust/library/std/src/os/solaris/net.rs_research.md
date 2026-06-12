# Research: sources/rust/library/std/src/os/solaris/net.rs

## Purpose
Adds Solaris-specific Unix-domain socket extension methods for exclusive binding.

## Important APIs/Data Structures
The unstable sealed trait `UnixSocketExt` defines `so_exclbind(bool)` and `exclbind() -> io::Result<bool>`. It is implemented for `std::os::unix::net::UnixDatagram` and `UnixStream`.

## Control Flow
Each trait method delegates to the socket's internal `Socket` through `AsInner`: reads call `exclbind()`, writes call `set_exclbind(excl)`.

## Dependencies
Depends on `crate::io`, `crate::os::unix::net`, `crate::sealed::Sealed`, and `crate::sys::AsInner`. It also depends on lower-level socket support for Solaris `SO_EXCLBIND` semantics.

## Integration Points
Exported by `std::os::solaris::net`. It extends the shared Unix socket types with Solaris-only behavior without modifying the generic Unix socket API.

## Risks
The API is unstable and target-specific. It relies on internal socket options being implemented for Solaris; if `set_exclbind` or `exclbind` behavior diverges from Solaris `setsockopt`, results may not match OS expectations.

## Test/Build Signals
No local tests are present. Build signals are Solaris cfg compilation and unstable feature tracking for `unix_socket_exclbind`.
