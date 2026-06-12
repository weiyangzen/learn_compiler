# Research: sources/rust/compiler/rustc_codegen_gcc/tests/run/volatile2.rs

## Purpose

`volatile2.rs` is a rustc_codegen_gcc run-test fixture focused on preserving repeated volatile reads and writes even when they fault. It compiles a small Rust program with the GCC backend and then validates behavior by process exit status, assertions, or observable side effects.

## Important APIs/Data Structures

The fixture declares libc `sigaction`, `mmap`, and `mprotect`, installs a SIGSEGV handler, uses static mutable counters/storage, and performs repeated `read_volatile`/`write_volatile` operations.

## Control Flow

`main` maps protected pages, triggers faults through volatile memory accesses, and expects the handler to count each access. The handler adjusts page permissions so execution can continue and finally checks the volatile count.

## Dependencies

The fixture is driven by the GCC backend `lang_tester` harness, normally with `mini_core` for no-std style tests or with `std` for host-only checks. It depends on Unix libc, signal handling, mmap/mprotect behavior, and volatile pointer APIs.

## Integration Points

The file integrates through `tests/run`, where it is compiled in debug and release modes by the harness. For cross targets, the same executable path can be copied into the configured VM/chroot runner.

## Risks

This is platform-sensitive and can fail if the optimizer removes volatile accesses, reorders them past signal-sensitive code, or if the runner's OS/signal ABI differs from the assumptions.

## Test/Build Signals

The leading `// Compiler:` and `// Run-time:` comments are the main test contract. Passing signals are successful compilation and the expected runtime status; failures point to ABI, lowering, optimizer, or platform-runner regressions depending on the fixture.
