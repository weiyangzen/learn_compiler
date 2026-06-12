# Research: sources/rust/library/compiler-builtins/etc/thumbv7em-none-eabi-renamed.json

## Purpose

This target specification defines a bare ARMv7E-M EABI target with a renamed LLVM target for compiler-builtins testing.

## Important APIs/Data Structures

Important fields include ARM architecture, soft-float EABI, `llvm-target: thumbv7em-none-eabi`, rust-lld linker settings, no std metadata, abort panics, static relocation, and 32-bit pointer width.

## Control Flow

Rust uses the JSON target to configure cross compilation and target metadata. The absence of host tools and std indicates an embedded no_std target.

## Dependencies

Dependencies are rustc custom target support, LLVM ARM backend support, and rust-lld.

## Integration Points

It integrates with embedded/no-OS compiler-builtins test workflows and target-specific symbol-check behavior.

## Risks

Incorrect target metadata can change cfgs, linking, atomic width, panic strategy, or generated ABI, making test results misleading.

## Test/Build Signals

Build signal is successful cross compilation using this JSON target, usually with no-OS stack checks skipped.
