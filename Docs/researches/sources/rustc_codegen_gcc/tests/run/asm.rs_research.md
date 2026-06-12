# Research: sources/rustc_codegen_gcc/tests/run/asm.rs

## Purpose

This runtime fixture exercises x86_64 inline assembly, global assembly, register operands, constants, symbols, memory copy, and clobber behavior.

## Important APIs and Data Structures

Important APIs are `std::arch::asm`, `global_asm!`, `extern "C" add_asm`, `mem_cpy`, named/explicit registers, `inout`, `lateout`, `const`, `sym`, and ATT/intel syntax options.

## Control Flow

On x86_64 it defines an assembly `add_asm`, runs many inline assembly snippets, asserts register results, calls symbol operands, copies bytes with `rep movsb`, and checks register/clobber behavior. Non-x86_64 paths compile less of this code through cfg gates.

## Dependencies

The fixture depends on the standard library, rustc, and the GCC backend's lowering for the language features used in the file.

## Integration Points

It integrates with `tests/lang_tests.rs` or related run harnesses as a runtime fixture with expectations encoded in leading comments.

## Risks

The risk is operand allocation, syntax translation, clobber tracking, symbol relocation, or global assembly emission diverging from rustc semantics.

## Test and Build Signals

The expected runtime status is 0 when assembly support works for the target.
