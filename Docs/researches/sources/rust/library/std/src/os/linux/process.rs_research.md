# Research: sources/rust/library/std/src/os/linux/process.rs

## Purpose

`sources/rust/library/std/src/os/linux/process.rs` adds linux-specific process extensions, including pidfd support on Linux or system-handle access on Motor OS.

## Important APIs and Data Structures

- Public traits: `ChildExt`, `CommandExt`.
- Public structs: `PidFd`.
- Key methods/functions: `kill(&self) -> Result<()>`, `wait(&self) -> Result<ExitStatus>`, `try_wait(&self) -> Result<Option<ExitStatus>>`, `as_inner(&self) -> &InnerPidFd`, `from_inner(inner: InnerPidFd) -> PidFd`, `into_inner(self) -> InnerPidFd`, `as_raw_fd(&self) -> RawFd`, `from_raw_fd(fd: RawFd) -> Self`, `into_raw_fd(self) -> RawFd`, `as_fd(&self) -> BorrowedFd<'_>`, `pidfd(&self) -> Result<&PidFd>`, `into_pidfd(self) -> crate::result::Result<PidFd, Self> where Self: Sized`, `create_pidfd(&mut self, val: bool) -> &mut process::Command`.

## Control Flow

- Wrapper methods forward from public process types to inner process/sys representations via `AsInner`, `AsInnerMut`, `FromInner`, and `IntoInner`.
- Ownership conversions bridge process descriptors or handles with raw-fd and owned-fd APIs where supported.

## Dependencies

- Direct imports/re-exports include `use crate::io::Result`, `use crate::os::unix::io::{AsFd, AsRawFd, BorrowedFd, FromRawFd, IntoRawFd, OwnedFd, RawFd}`, `use crate::process::{self, ExitStatus}`, `use crate::sealed::Sealed`, `use crate::sys::{AsInner, AsInnerMut, FromInner, IntoInner}`, `use crate::sys::{fd::FileDesc, linux::pidfd::PidFd as InnerPidFd}`.
- It forwards through `crate::sys` inner types using `AsInner`, `FromInner`, `IntoInner`, or target-specific sys modules.
- Extension traits are sealed with `crate::sealed::Sealed`, limiting external implementations.
- Conditional compilation gates include `cfg(not(doc))`, `cfg(doc)`.

## Integration Points

- Integrated through the target-specific `std::os` namespace and the surrounding standard-library module tree.
- Depends on shared `crate::sys` or platform ABI modules when the file exposes behavior rather than only declarations.

## Risks

- Process handles are lifecycle-sensitive; ownership transfer must not introduce pid reuse races, double-close bugs, or stale-handle access.
- The public extension trait must stay sealed and cfg-gated so unsupported targets do not expose unusable APIs.

## Test and Build Signals

- Build signals are target-only compile tests for the extension trait and conversion impls.
- Runtime signals include spawning a child, retrieving the descriptor or handle, and validating wait/kill or handle identity behavior.
