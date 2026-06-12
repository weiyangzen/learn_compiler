# Research: sources/rust/compiler/rustc_codegen_gcc/tests/no_builtins/with_builtins.rs

## Purpose

`with_builtins.rs` is the companion fixture that checks behavior when compiler builtins are available. It helps distinguish backend lowering bugs from missing runtime helper linkage.

## Important APIs/Data Structures

The important APIs are the crate-level attributes and small functions/operations in the file that are expected to compile or link successfully with builtins present.

## Control Flow

The surrounding workflow compiles this file under a configuration where builtins should be linked. The source itself stays small so the control flow primarily exercises helper-symbol availability.

## Dependencies

Dependencies are the compiler-builtins crate or equivalent runtime library, rustc_codegen_gcc, and the selected target's support library conventions.

## Integration Points

It integrates with `no_builtins.rs` as an A/B check for runtime helper handling in GCC backend builds.

## Risks

Risks include optimization removing the helper-requiring operation, target differences in which operations lower to library calls, and accidentally linking builtins in both test variants.

## Test/Build Signals

Signals are successful compile/link/run behavior with builtins enabled and clear contrast with the no-builtins configuration.
