# Research: sources/rust/library/core/src/os/darwin/mod.rs

## Purpose

This file defines the Darwin-specific `core::os::darwin` module for Apple platforms. It is a small module whose primary current role is to expose Objective-C interop support under `pub mod objc`.

The module-level documentation explains that "Darwin" means the underlying core OS shared by macOS, iOS, tvOS, watchOS, and visionOS, and warns not to confuse that with target-triple suffixes such as `x86_64-apple-darwin`.

## Important APIs/Data Structures

- The module is gated by `#![unstable(feature = "darwin_objc", issue = "145496")]`.
- `#![doc(cfg(target_vendor = "apple"))]` marks the documentation as Apple-vendor-specific.
- `pub mod objc;` exposes the Objective-C class and selector types/macros defined in `objc.rs`.

There are no local structs, enums, functions, or macros in this file beyond the submodule export.

## Control Flow

The file has no runtime control flow. Its behavior is compile-time module organization: when included by `core::os::mod`, it makes the nested `objc` module available.

## Dependencies

The only direct dependency is the sibling `objc.rs` module. Availability depends on the parent `core::os` module's target configuration, especially `#[cfg(any(target_vendor = "apple", doc))]`.

## Integration Points

The module integrates with `core::os::mod` as the Apple-specific branch of OS support. Downstream code reaches the Objective-C helpers through paths such as `core::os::darwin::objc::class!` and `core::os::darwin::objc::selector!`.

The unstable feature gate makes this part of the internal or nightly-facing surface rather than stable portable `core`.

## Risks

The main risk is configuration drift: if the parent module exposes `darwin` under a target where Objective-C linker/runtime support is not meaningful, users may see confusing compile or link behavior. Documentation wording is also important because "Darwin" has both OS-family and target-triple meanings.

Any additional exports added here inherit the unstable `darwin_objc` context unless explicitly split out, so feature-gate design should be reviewed before broadening this module.

## Test/Build Signals

Build signals are primarily cfg and documentation builds. The file should compile when `target_vendor = "apple"` or when building docs with `doc` cfg enabled. Because it has no runtime code, failures are likely to appear as module-resolution, feature-gate, or doc-cfg issues.
