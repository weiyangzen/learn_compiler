# Research: sources/rust/library/core/src/os/darwin/objc.rs

## Purpose

This file defines the unstable Objective-C interop surface exposed from `core::os::darwin::objc`. It provides Rust-side opaque representations of Objective-C class and selector handles plus compiler-backed macros to reference classes and selectors from string literals.

The intent is to make Objective-C metadata references available from `core` on Apple platforms without depending on `std`.

## Important APIs/Data Structures

- `pub enum objc_class` is an opaque `#[repr(u8)]` stand-in for Objective-C's `struct objc_class`.
- `pub enum objc_selector` is an opaque `#[repr(u8)]` stand-in for Objective-C's `struct objc_selector`.
- `pub type Class = *mut objc_class` represents Objective-C `Class`.
- `pub type SEL = *mut objc_selector` represents Objective-C `SEL`.
- `pub macro class($classname:expr)` creates a compiler-recognized external static marked `#[rustc_objc_class = $classname]` and returns its value as `Class`.
- `pub macro selector($methname:expr)` creates a compiler-recognized external static marked `#[rustc_objc_selector = $methname]` and returns its value as `SEL`.
- `Debug` impls for the opaque enums print only `objc_class` or `objc_selector` debug structs, intentionally not exposing internals.

The hidden enum variants are marked as temporary implementation details under separate unstable features, preventing construction from becoming a public contract.

## Control Flow

There is no ordinary runtime branching. The macros expand to `unsafe extern "C"` static declarations with `safe static VAL` and return `VAL`. The comments note that Objective-C class and selector references may have multiple definitions across dynamic library boundaries, so the macros expose the value of the static but not a stable way to take the address of that static.

The compiler attributes on those static declarations are the core mechanism. They instruct the compiler/object backend to produce the appropriate Objective-C metadata reference.

## Dependencies

The file depends directly on `crate::fmt` for `Debug`. The macros depend on rustc-only attributes `rustc_objc_class` and `rustc_objc_selector`, enabled with `#[allow_internal_unstable(rustc_attrs)]`.

It also depends on the parent Darwin cfg and the unstable feature `darwin_objc`. Practical runtime use depends on Apple Objective-C ABI/linker behavior, although this file does not call Objective-C runtime functions itself.

## Integration Points

The public path is `core::os::darwin::objc`. Users import the module and call `objc::class!("NSString")` or `objc::selector!("initWithCString:encoding:")`. These values can then be passed to lower-level FFI code that sends Objective-C messages or inspects runtime metadata.

The type aliases integrate with raw-pointer FFI APIs. Because the types are opaque Rust enums, they give a distinct pointer type while avoiding any promise about the memory layout of Objective-C runtime objects beyond pointer identity.

## Risks

The macros accept expressions, but the compiler attributes likely expect class or selector names that can be processed as Objective-C metadata references. Invalid or non-literal inputs may fail in compiler or linker phases rather than in this file.

The hidden enum variants and `#[repr(u8)]` are implementation details. Treating the enum values as constructible Rust values would be unsound for real Objective-C handles; users should work with the pointer aliases.

Dynamic library behavior is subtle: exposing the static value instead of its address is intentional. Changing that could break identity or linking assumptions across Apple platforms.

## Test/Build Signals

The doc examples are `no_run` and feature-gated with `#![feature(darwin_objc)]`, so they signal intended syntax but not runtime behavior. Useful build signals are Apple-target compilation, rustc support for the Objective-C attributes, and linker output for emitted class/selector references.

The `Debug` impls are simple compile-time checks that the opaque types satisfy formatting constraints. Real integration testing would need Apple targets and Objective-C runtime/linker validation.
