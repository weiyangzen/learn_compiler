# Research: sources/rustc_codegen_gcc/tests/run/volatile2.rs

## Purpose

This fixture checks that volatile loads and stores are neither removed nor coalesced by using page protections and a SIGSEGV counter.

## Important APIs and Data Structures

Important APIs are manual libc bindings for `sigaction`, `mmap`, and `mprotect`, global `COUNT`/`STORAGE`, `read_volatile`, `write_volatile`, and a SIGSEGV handler.

## Control Flow

`main` installs the handler, maps inaccessible pages, performs fourteen volatile accesses that should fault, and checks the volatile counter. The handler increments the counter and toggles page protections.

## Dependencies

The fixture depends on the standard library, rustc, and the GCC backend's lowering for the language features used in the file.

## Integration Points

It integrates with `tests/lang_tests.rs` or related run harnesses as a runtime fixture with expectations encoded in leading comments.

## Risks

The risk is volatile memory operations being optimized away, combined, speculated, or reordered enough to change the observed signal count.

## Test and Build Signals

Expected status is 0 with exactly 14 counted faults.
