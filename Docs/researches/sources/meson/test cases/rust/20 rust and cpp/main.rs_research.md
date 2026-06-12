# Research: sources/meson/test cases/rust/20 rust and cpp/main.rs

## Purpose
This Rust file belongs to the `20 rust and cpp` fixture in the `rust` Meson test family. It provides a Rust executable entry point whose process result is observed by the fixture.

## Important APIs/Data Structures
Defined Rust functions are `lib_length`, `main`; modules are none; imports are `std::ffi::CString`, `std::os::raw::c_char`; notable attributes/macros are `world`. Important data structures are crate modules, FFI declarations, generated bindgen modules, and scalar values checked by the test program.

## Control Flow
The visible control-flow elements are conditional paths and unsafe FFI blocks. Meson drives this source by compiling it into an executable, `rlib`, static library, shared library, cdylib, or proc-macro target, then optionally executing tests.

## Dependencies
This file depends on `std::ffi::CString`, `std::os::raw::c_char`, `C ABI symbols`. In mixed-language fixtures, C/C++ libraries, generated bindgen outputs, Cargo subprojects, or Meson dependency objects provide additional symbols at link time.

## Integration Points
Integration points include crate names assigned by Meson, generated Rust source lists, `extern` ABI boundaries, and Meson tests that run the resulting binary or C consumer. Public functions and `#[no_mangle]` exports are the primary contract with C or Rust sibling targets.

## Risks
Rust fixture risks include crate-name collisions, link-order issues across C/Rust boundaries, generated-source ordering, and differences between `rlib`, `staticlib`, `cdylib`, and proc-macro target semantics.

## Test/Build Signals
Build success verifies Meson's Rust compiler invocation and crate wiring. Runtime signals come from `meson test` entries, C consumers linking exported Rust symbols, and any JSON expectations attached to the fixture.
