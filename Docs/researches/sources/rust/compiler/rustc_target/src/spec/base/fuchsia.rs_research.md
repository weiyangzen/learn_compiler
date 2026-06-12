# Research: sources/rust/compiler/rustc_target/src/spec/base/fuchsia.rs

## Purpose
Defines common Fuchsia target options.

## Important APIs/Data Structures
Exposes `opts() -> TargetOptions`. It sets GNU LLD with `rust-lld`, Fuchsia-specific pre-link args, `Scrt1.o` startup objects for executable kinds, PIE, TLS, Unix family, dynamic linking, and non-leaf frame pointers.

## Control Flow
Builds a pre-link argument map for non-cc GNU linker usage, then returns target options with CRT object mappings.

## Dependencies
Uses linker flavor, frame pointer, link output kind, CRT object helpers, OS, and `cvs!`.

## Integration Points
Concrete Fuchsia targets inherit these linker flags and startup object choices, mirroring Clang Fuchsia behavior.

## Risks
Pre-link flags such as RELR packing, page size, and segment layout are linker-version-sensitive. Startup object mapping affects executable startup.

## Test/Build Signals
Fuchsia target link smoke tests, LLD flag compatibility, and startup object presence checks are key.
