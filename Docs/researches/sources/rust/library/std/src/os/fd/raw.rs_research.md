# Research: sources/rust/library/std/src/os/fd/raw.rs

## Purpose

`sources/rust/library/std/src/os/fd/raw.rs` supplies fd-specific raw C type aliases and, where present, the deprecated `stat` layout used by platform extension traits.

## Important APIs and Data Structures

- Public traits: `AsRawFd`, `FromRawFd`, `IntoRawFd`.
- Raw/type aliases: `RawFd` = `raw::c_int`, `RawFd` = `i32`.
- Key methods/functions: `as_raw_fd(&self) -> RawFd`, `from_raw_fd(fd: RawFd) -> Self`, `into_raw_fd(self) -> RawFd`, `from_raw_fd(fd: RawFd) -> RawFd`, `from_raw_fd(fd: RawFd) -> fs::File`, `from_raw_fd(raw_fd: RawFd) -> Self`.
- Unstable gates appear in this file: `unstable(feature = "unique_rc_arc", issue = "112566")`.
- Stable API attributes include `stable(feature = "rust1", since = "1.0.0")`, `stable(feature = "from_raw_os", since = "1.1.0")`, `stable(feature = "into_raw_os", since = "1.4.0")`, `stable(feature = "raw_fd_reflexive_traits", since = "1.48.0")`, `stable(feature = "asraw_stdio", since = "1.21.0")`, and 4 more.

## Control Flow

- There is little runtime control flow; this file is a compile-time ABI declaration layer.
- Architecture-specific `mod arch` blocks choose type aliases and `stat` field order for each supported target configuration.

## Dependencies

- Direct imports/re-exports include `use hermit_abi as libc`, `use moto_rt::libc`, `use super::owned::OwnedFd`, `use crate::fs`, `use crate::io`, `use crate::os::hermit::io::OwnedFd`, `use crate::os::raw`, `use crate::os::unix::io::AsFd`, `use crate::os::unix::io::OwnedFd`, `use crate::os::wasi::io::OwnedFd`, and 1 more.
- The implementation depends on libc-compatible constants, layouts, or syscalls for the target.
- It forwards through `crate::sys` inner types using `AsInner`, `FromInner`, `IntoInner`, or target-specific sys modules.
- Conditional compilation gates include `cfg(target_os = "hermit")`, `cfg(target_os = "motor")`, `cfg(not(target_os = "trusty"))`, `cfg(all(not(target_os = "hermit"), not(target_os = "motor")))`, `cfg(all(doc, not(any(target_arch = "wasm32", target_env = "sgx"))))`, `cfg(unix)`, `cfg(target_os = "wasi")`, `cfg(any(target_os = "hermit", target_os = "motor"))`, and 1 more.

## Integration Points

- Consumed by platform `fs::MetadataExt::as_raw_stat`, FFI users importing `std::os::<platform>::raw`, and compatibility code that mirrors C ABI names.
- Feeds the broader `std::os` raw-type story alongside the cross-platform `std::os::raw` compatibility module.

## Risks

- Any mismatch with libc headers breaks FFI, metadata accessors, or binary layout assumptions.
- Deprecated raw structs remain compatibility surface, so changes can be observable even when higher-level APIs are preferred.
- Architecture cfg drift is high risk because unsupported or newly added targets may select the wrong layout.

## Test and Build Signals

- Build signals are target `std` compilation and layout/type checks against libc for every gated architecture.
- Downstream signals include `MetadataExt::as_raw_stat` compatibility and C ABI interop tests using these aliases.
