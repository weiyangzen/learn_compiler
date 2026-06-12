# Research: sources/rust/tests/ui/process/win-inherit-handles.rs
## Purpose
This file is a process and std::process UI/runtime test for `win inherit handles`. It expected to compile and run; exercises process spawning/status behavior; contains unsafe/raw-pointer surface; depends on unstable feature gates. The leading source comment notes: `Tests `inherit_handles` by spawning a child process and checking its handle`.

## Important APIs/Data Structures
- declares `main`
- declares `parent`
- declares `child_handle_count`
- declares `child`
- declares `GetProcessHandleCount`

## Control Flow
- The file drives behavior through main function, assertions, loops/iteration, closures, macro expansion, process spawning, environment mutation/inspection, raw pointer or unsafe operations.
- Primary callable bodies include: `main`, `parent`, `child_handle_count`, `child`, `GetProcessHandleCount`.

## Dependencies
- imports `use std::os::windows::io::AsRawHandle;`
- imports `use std::os::windows::process::CommandExt;`
- imports `use std::process::{Command, Stdio};`
- imports `use std::time::Duration;`
- imports `use std::{env, io, thread};`
- imports `use std::os::windows::raw::HANDLE;`
- imports `use winapi::*;`
- compiletest directive `//@ only-windows`
- compiletest directive `//@ needs-subprocess`
- compiletest directive `//@ edition: 2024`
- attribute `#![feature(windows_process_extensions_inherit_handles)]`

## Integration Points
- Integrated through compiletest directives embedded at the top or inline in this source.
- Exercises OS process integration through `std::process` APIs and platform-specific status handling.

## Risks
- Process and environment tests can be sensitive to host OS behavior, inherited descriptors, locale, or test harness isolation.
- Unsafe/raw-pointer cases rely on exact aliasing, validity, and representation rules; small MIR or optimizer changes may alter diagnostics or behavior.
- Feature-gated syntax or APIs may change as unstable language/compiler features evolve.

## Test/Build Signals
- Directive signal: `//@ run-pass`
- Directive signal: `//@ only-windows`
- Directive signal: `//@ needs-subprocess`
- Directive signal: `//@ edition: 2024`
- Source size: 81 lines; non-comment Rust tokens are present in this listed file only.
