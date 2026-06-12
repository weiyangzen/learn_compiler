# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/avr.rs

## Purpose
This file provides an AVR `abort` intrinsic for environments where LLVM lowers unreachable or abort paths to a runtime `abort` call.

## Important APIs/Data Structures
It defines `pub unsafe extern "C" fn abort() -> !` inside the `intrinsics!` macro.

## Control Flow
The function loops forever. It deliberately avoids panic or recovery because reaching it may indicate `core::intrinsics::abort()` or undefined behavior in an environment without traps.

## Dependencies
It depends only on the crate `intrinsics!` macro and AVR target behavior described by LLVM lowering.

## Integration Points
The symbol satisfies runtime linkage for AVR codegen paths that cannot emit a trap instruction.

## Risks
An infinite loop is the chosen terminal behavior; replacing it with panic or restart could recurse or depend on unavailable runtime facilities.

## Test/Build Signals
Cross-building AVR targets and symbol-check are the practical signals. Runtime tests are limited because abort is intentionally non-returning.
