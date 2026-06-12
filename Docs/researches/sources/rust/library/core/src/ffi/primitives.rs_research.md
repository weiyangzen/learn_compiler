# Research: sources/rust/library/core/src/ffi/primitives.rs

## Purpose

This file defines Rust type aliases matching C primitive ABI types for FFI use. It centralizes target-specific decisions for C integer, character, and floating types while keeping the module standalone enough to be parsed independently for core C type discovery.

## Important APIs and Data Structures

- `type_alias!` emits documented, stable public aliases using included per-type documentation files.
- Stable aliases include `c_char`, signed and unsigned fixed C integer families, `c_float`, and `c_double`.
- Unstable aliases include `c_size_t = usize`, `c_ptrdiff_t = isize`, and `c_ssize_t = isize`.
- `c_char_definition` chooses `u8` for known unsigned-char targets and `i8` otherwise.
- `c_long_definition` chooses 64-bit `long` on non-Windows 64-bit targets and wasm32 Linux, otherwise 32-bit.
- `c_int_definition` chooses 16-bit `int` for AVR and MSP430, otherwise 32-bit.
- `c_double_definition` maps AVR `double` to `f32`, otherwise `f64`.

## Control Flow

There is no runtime control flow. Compile-time `crate::cfg_select!` blocks select target-appropriate private aliases, and public aliases point to those selected definitions. The large `c_char_definition` decision captures architecture, vendor, and OS exceptions before falling back to signed `char`.

## Dependencies

The file depends on `crate::cfg_select!` and a set of nearby documentation files such as `c_char.md`, `c_int.md`, and `c_double.md`. It relies on target configuration values supplied by the compiler, including architecture, OS, vendor, pointer width, Windows status, and AVR/MSP430 special cases.

## Integration Points

These aliases are re-exported by `core::ffi::mod.rs` and are referenced by FFI APIs, `CStr`, and `VaArgSafe` checks. They must match the compiler and platform C ABI, not just Rust primitive preferences. The definitions also feed documentation and downstream code that needs ABI-correct signatures.

## Risks

Incorrect target cfg selection causes ABI mismatches at FFI boundaries. `c_char` signedness is especially sensitive because it varies by architecture, OS, and vendor. The unstable size aliases are currently equivalent to pointer-sized Rust integers but explicitly leave room for future platform exceptions. AVR `double = f32` and 16-bit `int` targets are non-obvious compatibility hazards.

## Test and Build Signals

The main signals are cross-target builds and ABI tests that compare Rust aliases with C headers or compiler expectations. The related `va_list.rs` compile-time checks ensure key `core::ffi` aliases implement `VaArgSafe` where expected. Rustdoc also exercises included documentation files and `doc(cfg(true))` behavior.
