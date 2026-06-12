# Research: sources/rust/library/std/src/os/fd/owned.rs

## Purpose

`sources/rust/library/std/src/os/fd/owned.rs` implements the IO-safety layer for Unix-like file descriptors: borrowed descriptors with lifetimes and owned descriptors that close on drop.

## Important APIs and Data Structures

- Public traits: `AsFd`.
- Public structs: `BorrowedFd`, `OwnedFd`.
- Key methods/functions: `try_clone(&self) -> io::Result<Self>`, `try_clone_to_owned(&self) -> io::Result<OwnedFd>`, `as_raw_fd(&self) -> RawFd`, `into_raw_fd(self) -> RawFd`, `from_raw_fd(fd: RawFd) -> Self`, `is_terminal(&self) -> bool`, `as_fd(&self) -> BorrowedFd<'_>`.
- Local macros: `impl_is_terminal!`.
- Unstable gates appear in this file: `unstable(feature = "sealed", issue = "none")`, `unstable(feature = "unique_rc_arc", issue = "112566")`.
- Stable API attributes include `stable(feature = "io_safety", since = "1.63.0")`, `stable(feature = "is_terminal", since = "1.70.0")`, `stable(feature = "asfd_ptrs", since = "1.64.0")`, `stable(feature = "asfd_rc", since = "1.69.0")`, `stable(feature = "anonymous_pipe", since = "1.87.0")`.

## Control Flow

- `BorrowedFd::borrow_raw` creates a lifetime-bound descriptor after rejecting `-1`; `OwnedFd::from_raw_fd` assumes ownership of an open descriptor.
- `try_clone_to_owned` uses target-specific duplication (`fcntl`, unsupported stubs, or Motor duplication) and avoids stdio descriptor numbers where applicable.
- `Drop` closes owned descriptors with platform-specific close calls; conversion impls connect files, sockets, pipes, and stdio handles to `AsFd`/`OwnedFd`.

## Dependencies

- Direct imports/re-exports include `use moto_rt::libc`, `use super::raw::{AsRawFd, FromRawFd, IntoRawFd, RawFd}`, `use crate::fs`, `use crate::marker::PhantomData`, `use crate::mem::ManuallyDrop`, `use crate::sys::cvt`, `use crate::sys::{AsInner, FromInner, IntoInner}`, `use crate::{fmt, io}`.
- The implementation depends on libc-compatible constants, layouts, or syscalls for the target.
- It forwards through `crate::sys` inner types using `AsInner`, `FromInner`, `IntoInner`, or target-specific sys modules.
- Extension traits are sealed with `crate::sealed::Sealed`, limiting external implementations.
- Conditional compilation gates include `cfg(target_os = "motor")`, `cfg(not(target_os = "trusty"))`, `cfg(not(any(target_os = "espidf", target_os = "vita")))`, `cfg(any(target_os = "espidf", target_os = "vita"))`, `cfg(any(target_arch = "wasm32", target_os = "hermit", target_os = "trusty"))`, `cfg(not(target_os = "hermit"))`, `cfg(unix)`, `cfg(target_os = "hermit")`, and 2 more.

## Integration Points

- Underpins `std::os::fd` and the Unix/WASI/Hermit raw-fd compatibility imports.
- Connects `fs::File`, networking sockets, anonymous pipes, and stdio handles to raw and owned descriptor APIs.

## Risks

- The central risk is IO safety: invalid descriptors, double ownership, descriptor reuse after close, and incorrect `-1` niche handling.
- Close-on-exec and duplication behavior differs across platforms, especially ESP-IDF, Vita, Hermit, Trusty, WASM, SGX, and Motor.
- Drop intentionally ignores close errors, so any behavioral change must consider POSIX EINTR semantics and descriptor reuse hazards.

## Test and Build Signals

- Signals include the local fd tests for raw/owned conversions and niche optimization, plus platform builds across every cfg branch.
- Runtime tests should duplicate, borrow, convert, and drop descriptors while checking that ownership is transferred exactly once.
