# Research: sources/rust/src/tools/miri/src/shims/native_lib/trace/parent.rs

## Purpose
This file implements the supervisor process that ptraces the Miri child during native FFI calls. It detects accesses to protected Miri heap pages and returns ordered memory access events.

## Important APIs/Data Structures
`ExecEvent` normalizes IPC, wait, signal, syscall, and process-death events. `ChildListener` polls both `waitid` and IPC. `ExecEnd` carries supervisor termination status. Atomics `PAGE_ADDR`, `PAGE_SIZE`, and `PAGE_COUNT` are written through ptrace to control injected page-protection helpers. `mempr_off` and `mempr_on` are extern functions executed in the child by replacing its instruction pointer.

## Control Flow
`sv_loop` handles the initial child stop, then iterates events. `Start` records allowed pages and stack, confirms setup, waits for the child stop, and continues under syscall tracing. `End` sends accumulated `MemEvents`. `SIGSEGV` during tracing invokes `handle_segfault`, which validates the fault address, disassembles the current instruction with Capstone, records read/write events, temporarily unprotects the page, single-steps the instruction, reprotects pages, and resumes tracing.

## Dependencies
The module depends on `nix` ptrace/signal/wait APIs, `ipc_channel`, `capstone`, Linux user registers, x86 or x86_64 instruction semantics, and native-lib event types.

## Integration Points
`child.rs` forks into this loop during tracing initialization. `native_lib/mod.rs` consumes the resulting `MemEvents` to expose read provenance and process native writes.

## Risks
The implementation is architecture-specific and assumes at most one memory operand per x86 instruction. Disassembly errors or unrecognized multi-memory behavior panic. Real segfaults terminate the child. Register and stack manipulation must avoid unwinding and must restore page protections reliably.

## Test/Build Signals
Signals include tracing tests for reads, writes, conditional writes, accesses spanning adjacent pages, real segfault diagnostics, syscall pass-through, child process death, and both x86 and x86_64 builds.
