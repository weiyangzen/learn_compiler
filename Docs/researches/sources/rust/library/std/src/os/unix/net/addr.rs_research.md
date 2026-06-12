# Research: sources/rust/library/std/src/os/unix/net/addr.rs

## Purpose
Implements Unix-domain socket address construction, parsing, formatting, and Linux-style abstract namespace extension support.

## Important APIs/Data Structures
`SocketAddr` wraps `libc::sockaddr_un` plus length. The private `AddressKind` distinguishes unnamed, pathname, and abstract addresses. `sockaddr_un(path)` builds a raw address from a `Path`. On Android/Linux/Cygwin, `SocketAddrExt` supports `from_abstract_name` and `as_abstract_name`.

## Control Flow
Path construction rejects interior null bytes and overlong `sun_path` values, copies bytes into a zeroed `sockaddr_un`, and computes the kernel length. `SocketAddr::new` accepts a syscall closure, then normalizes through `from_parts`. `from_parts` validates `AF_UNIX`, handles zero-length unnamed datagrams, and corrects OpenBSD returned lengths. `address()` classifies by length and first `sun_path` byte.

## Dependencies
Depends on `libc::sockaddr_un`, `crate::os::unix::ffi::OsStrExt`, `ByteStr`, `Path`, `crate::sys::cvt`, and Linux extension traits under target cfgs.

## Integration Points
Used by `UnixStream`, `UnixListener`, `UnixDatagram`, and ancillary receive paths. It is publicly re-exported through `std::os::unix::net`.

## Risks
Address interpretation is platform-sensitive: abstract addresses use a leading NUL only on selected targets, unnamed socket reporting differs across OSes, and OpenBSD requires special length correction. Unsafe transmutation of `sun_path` into byte slices assumes compatible `c_char` storage.

## Test/Build Signals
`unix/net/tests.rs` covers long path errors, abstract address formatting and construction, unnamed datagram addresses, and abstract stream/datagram operations on supported targets.
