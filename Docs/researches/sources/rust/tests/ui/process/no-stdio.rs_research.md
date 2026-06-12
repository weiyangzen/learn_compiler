# Research: sources/rust/tests/ui/process/no-stdio.rs
## Purpose
This file is a process and std::process UI/runtime test for `no stdio`. It expected to compile and run; exercises process spawning/status behavior; contains unsafe/raw-pointer surface; depends on unstable feature gates. The leading source comment notes: `Writing to stdout & stderr should not panic.`.

## Important APIs/Data Structures
- declares `without_stdio`
- declares `assert_fd_is_valid`
- declares `DWORD`
- declares `HANDLE`
- declares `BOOL`
- declares `GetStdHandle`
- declares `SetStdHandle`
- declares `main`

## Control Flow
- The file drives behavior through main function, assertions, closures, macro expansion, process spawning, environment mutation/inspection, raw pointer or unsafe operations, lifetime/region constraints.
- Primary callable bodies include: `without_stdio`, `assert_fd_is_valid`, `GetStdHandle`, `SetStdHandle`, `main`.
- The control path deliberately reaches an error, panic, or explicit exit condition to test emitted status/diagnostics.

## Dependencies
- imports `extern crate libc;`
- imports `use std::env;`
- imports `use std::ffi::c_int;`
- imports `use std::io::{self, Read, Write};`
- imports `use std::process::{Command, Stdio};`
- compiletest directive `//@ ignore-android`
- compiletest directive `//@ needs-subprocess`
- attribute `#![feature(rustc_private)]`
- attribute `#[cfg(unix)]`
- attribute `#[cfg(windows)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.
- Exercises OS process integration through `std::process` APIs and platform-specific status handling.
- Uses conditional compilation, so platform or configuration coverage is part of the integration surface.

## Risks
- Process and environment tests can be sensitive to host OS behavior, inherited descriptors, locale, or test harness isolation.
- Unsafe/raw-pointer cases rely on exact aliasing, validity, and representation rules; small MIR or optimizer changes may alter diagnostics or behavior.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Directive signal: `//@ run-pass`
- Directive signal: `//@ ignore-android`
- Directive signal: `//@ needs-subprocess`
- Inline diagnostic expectation: `const STD_ERROR_HANDLE: DWORD = -12i32 as DWORD;`
- Inline diagnostic expectation: `let c = doit(STD_ERROR_HANDLE);`
- Inline diagnostic expectation: `doit(STD_ERROR_HANDLE, c);`
- Source size: 138 lines; non-comment Rust tokens are present in this listed file only.
