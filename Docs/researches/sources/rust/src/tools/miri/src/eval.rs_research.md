# Research: sources/rust/src/tools/miri/src/eval.rs

## Purpose
This file sets up and runs a Miri interpreter instance. It defines runtime configuration, creates the initial evaluation context, manages the main thread lifecycle, calls the program entry point, runs threads to completion or error, and performs exit and leak handling.

## Important APIs and Data Structures
- `MiriEntryFnType` distinguishes normal rustc entry handling from direct `MiriStart`.
- `MiriConfig` contains Miri runtime settings for environment, validation, borrow tracking, isolation, data races, GenMC, weak memory, diagnostics, scheduling, native libraries, memory behavior, and target emulation.
- `MainThreadState` models global constructors, main execution, TLS destructors, shutdown yielding, and completion.
- `create_ecx` builds an `InterpCx<MiriMachine>`, prepares `argc`/`argv`, Windows command-line data, and late machine initialization.
- `call_main` pushes the first stack frame through either the Rust `start` lang item or the Miri start function.
- `eval_entry` runs the interpreter, reports errors, performs leak checks, and maps the program exit code to the driver result.
- `args_to_utf16_command_string` implements Windows command-line encoding.

## Control Flow
`create_ecx` constructs typing and layout contexts, verifies the sysroot has MIR, allocates immutable argument strings and pointer arrays, stores argument roots for platform shims and GC, optionally builds the Windows UTF-16 command line, and installs a main-thread stack-empty callback. That callback first runs global constructors, then calls `main`, then runs TLS destructors, optionally yields the main thread briefly for background threads outside GenMC mode, and finally terminates the main thread. Non-GenMC main completion stops the machine with `TerminationInfo::Exit`; GenMC main completion informs GenMC and allows exploration to continue.

`eval_entry` creates the context, runs `run_threads` inside `catch_unwind`, reports the final interpreter error through diagnostics, checks live threads and leaked allocations when requested, and returns either success, the program's non-zero exit code, or the rustc driver failure code. Windows argument encoding quotes and escapes arguments according to Windows parsing rules and appends a NUL terminator.

## Dependencies
The file depends on rustc typing, layout, entry, target, and diagnostics APIs; `MiriMachine`; concurrency thread lifecycle and GenMC context; global constructor and TLS shim states; diagnostics leak reporting; memory allocation APIs; argument string helpers; and panic handling for Miri ICE reporting.

## Integration Points
This is the bridge between the rustc driver-facing entry point and Miri's interpreter loop. It configures `MiriMachine`, supplies the initial stack-empty behavior to `ThreadManager`, gives platform shims access to argc/argv/cmdline roots, and invokes diagnostics after execution. Leak checking integrates with machine static roots and thread termination state.

## Risks
Configuration defaults are broad and affect many subsystems, so changes can alter Miri behavior globally. The main-thread shutdown yield limit is heuristic and interacts with preemption settings. GenMC mode has special exit semantics that must not accidentally stop exploration early. Argument allocation must keep roots visible to GC and platform shims. `catch_unwind` distinguishes rustc fatal errors from Miri ICEs, so panic handling must remain precise.

## Test and Build Signals
The file contains unit tests for Windows command-line quoting and argv0 quote rejection. Integration signals include normal program exit, non-zero exit codes, global constructors, TLS destructors, leak checks, live-thread leak errors, GenMC main-thread completion, sysroot MIR availability errors, argument passing on Unix and Windows, and panic/ICE diagnostic paths.
