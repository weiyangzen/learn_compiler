# Research: sources/rust/compiler/rustc_codegen_cranelift/rust-toolchain.toml

## Purpose

`rust-toolchain.toml` pins the nightly toolchain and required rustup components for building cg_clif.

## Important APIs/Data Structures

The file declares `channel = "nightly-2026-04-28"`, components `rust-src`, `rustc-dev`, `llvm-tools`, and `rustfmt`, and `profile = "minimal"`.

## Control Flow

Rustup reads the file when commands run in the repository, installs or selects the toolchain, and makes components available for backend compilation, rust-src sysroot builds, and tooling.

## Dependencies

Dependencies are rustup, the specified nightly distribution, and availability of the listed components for the host platform.

## Integration Points

It integrates with `rustc_info.rs`, `scripts/rustup.sh`, `build_backend.rs`, `build_sysroot.rs`, and any developer shell invoking cargo/rustc in the cg_clif directory.

## Risks

Risks include nightly expiration or component unavailability, rustc-private API changes requiring source updates, and scripts rewriting the channel during rustup maintenance.

## Test/Build Signals

Signals are `rustup show active-toolchain` selecting the pinned nightly, `rustc-dev` and `rust-src` being installed, and `./y.sh build` finding rustc internals and standard-library sources.
