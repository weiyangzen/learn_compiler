# Research: sources/rust/library/std/src/os/fortanix_sgx/io.rs

## Purpose

`sources/rust/library/std/src/os/fortanix_sgx/io.rs` exposes SGX-specific raw file descriptor traits for TCP networking, where descriptors may be shared by cloned objects.

## Important APIs and Data Structures

- Public traits: `AsRawFd`, `FromRawFd`, `TryIntoRawFd`.
- Public structs: `TcpStreamMetadata`, `TcpListenerMetadata`.
- Key methods/functions: `as_raw_fd(&self) -> RawFd`, `from_raw_fd(fd: RawFd, metadata: Self::Metadata) -> Self`, `try_into_raw_fd(self) -> Result<RawFd, Self>`, `from_raw_fd(fd: RawFd, metadata: Self::Metadata) -> net::TcpStream`, `from_raw_fd(fd: RawFd, metadata: Self::Metadata) -> net::TcpListener`.
- Unstable gates appear in this file: `unstable(feature = "sgx_platform", issue = "56975")`.

## Control Flow

- `AsRawFd` reads the nested SGX usercall descriptor from TCP stream/listener internals.
- `FromRawFd` reconstructs TCP stream/listener wrappers from a raw descriptor plus metadata such as local and peer addresses.
- `TryIntoRawFd` consumes a TCP object only when it can recover the unique inner descriptor; otherwise it rebuilds and returns the original object.

## Dependencies

- Direct imports/re-exports include `use crate::net`, `pub use crate::sys::abi::usercalls::raw::Fd as RawFd`, `use crate::sys::{self, AsInner, FromInner, IntoInner, TryIntoInner}`.
- It forwards through `crate::sys` inner types using `AsInner`, `FromInner`, `IntoInner`, or target-specific sys modules.

## Integration Points

- Integrated through the target-specific `std::os` namespace and the surrounding standard-library module tree.
- Depends on shared `crate::sys` or platform ABI modules when the file exposes behavior rather than only declarations.

## Risks

- SGX descriptors differ from Unix descriptors; ownership transfer is only safe when no clones share the descriptor.
- Missing or wrong metadata can reconstruct network objects with incomplete address state.

## Test and Build Signals

- Build signals require the `x86_64-fortanix-unknown-sgx` target and the `sgx_platform` gate.
- Runtime signals are successful TCP descriptor extraction, reconstruction with metadata, and failure on non-unique cloned descriptors.
