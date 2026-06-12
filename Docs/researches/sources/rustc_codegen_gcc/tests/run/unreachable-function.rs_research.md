# Research: sources/rustc_codegen_gcc/tests/run/unreachable-function.rs

## Purpose

This fixture checks that a function ending in noreturn inline assembly does not crash backend control-flow generation.

## Important APIs and Data Structures

Important APIs are x86_64 `asm!` with `options(noreturn)`, syscall register inputs, and a fallback `std::process::exit` path.

## Control Flow

`main` calls `exit_syscall(0)` and has a later `exit(1)` that should be unreachable.

## Dependencies

The fixture depends on the standard library, rustc, and the GCC backend's lowering for the language features used in the file.

## Integration Points

It integrates with `tests/lang_tests.rs` or related run harnesses as a runtime fixture with expectations encoded in leading comments.

## Risks

The risk is unreachable block handling after noreturn inline assembly causing backend crashes or wrong fallthrough code.

## Test and Build Signals

Expected status is 0.
