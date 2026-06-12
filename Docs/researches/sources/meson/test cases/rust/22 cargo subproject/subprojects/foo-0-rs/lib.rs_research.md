# Research: sources/meson/test cases/rust/22 cargo subproject/subprojects/foo-0-rs/lib.rs

## Purpose
This Rust file belongs to the `22 cargo subproject/subprojects/foo-0-rs` fixture in the `rust` Meson test family. It is compiled as a Rust fixture source, library crate, proc-macro, or executable component depending on the neighboring Meson target.

## Important APIs/Data Structures
Defined Rust functions are `extra_func`, `rust_func`; modules are none; imports are none; notable attributes/macros are `cfg`, `no_mangle`, `assert`. Important data structures are crate modules, FFI declarations, generated bindgen modules, and scalar values checked by the test program.

## Control Flow
The visible control-flow elements are unsafe FFI blocks and assertion-driven test checks. Meson drives this source by compiling it into an executable, `rlib`, static library, shared library, cdylib, or proc-macro target, then optionally executing tests.

## Dependencies
This file depends on `C ABI symbols`. In mixed-language fixtures, C/C++ libraries, generated bindgen outputs, Cargo subprojects, or Meson dependency objects provide additional symbols at link time.

## Integration Points
Integration points include crate names assigned by Meson, generated Rust source lists, `extern` ABI boundaries, and Meson tests that run the resulting binary or C consumer. Public functions and `#[no_mangle]` exports are the primary contract with C or Rust sibling targets.

## Risks
Rust fixture risks include crate-name collisions, link-order issues across C/Rust boundaries, generated-source ordering, and differences between `rlib`, `staticlib`, `cdylib`, and proc-macro target semantics.

## Test/Build Signals
Build success verifies Meson's Rust compiler invocation and crate wiring. Runtime signals come from `meson test` entries, C consumers linking exported Rust symbols, and any JSON expectations attached to the fixture.
