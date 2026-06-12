# Research: sources/rust/library/unwind/src/lib.rs

## Purpose
Selects and links platform-specific unwinder support for Rust's panic-unwind runtime.

## Important APIs/data structures
The crate is `no_std`, unstable, and mostly exposes modules selected by `cfg_select!`: `libunwind`, `unwinding`, `wasm`, or no unwinder. It also contains many target-specific `#[link] unsafe extern "C"` declarations.

## Control flow
Top-level cfg selection picks the implementation module by target. Subsequent cfg blocks add linker dependencies for musl, Hexagon musl, OHOS, Android, Linux GNU/uClibc, Redox, Fortanix SGX, BSDs, Solaris/illumos, DragonFly, Haiku, AIX, NTO, Hurd, and Windows GNU LLVM.

## Dependencies
Depends on `libc` inclusion for non-Windows-MSVC targets and on target-specific native unwinder libraries such as `unwind`, `gcc_s`, `gcc_eh`, `c++abi`, or `dl`.

## Integration points
Consumed by panic runtime and standard-library builds. Feature flags from `std`/`sysroot` control LLVM or system libunwind choices.

## Risks
Link ordering and target cfg accuracy are critical. Conflicting musl/OHOS features produce compile errors, while unsupported Android `llvm-libunwind` is rejected.

## Test/build signals
Validation is cross-target linking of std and panic-unwind. `deny(unsafe_op_in_unsafe_fn)` enforces unsafe hygiene inside this crate.
