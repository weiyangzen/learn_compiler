# Research: sources/rust/library/compiler-builtins/libm/src/math/arch/x86/sqrt.rs

## Purpose

Provides SSE/SSE2 square-root operations for x86 targets.

## Important APIs/Data Structures

`sqrtf(f32)` uses `sqrtss`; `sqrt(f64)` uses `sqrtsd` inline assembly.

## Control Flow

Each function executes the scalar SSE square-root instruction in place and returns the modified XMM register.

## Dependencies

Depends on `core::arch::asm` and parent gating behind SSE2.

## Integration Points

Selected by public sqrt functions through x86 arch dispatch and used indirectly by algorithms such as hypot.

## Risks

Assembly register class and target-feature gating are critical; scalar instructions must preserve expected NaN/exception behavior.

## Test/Build Signals

SSE2 x86/x86_64 build plus sqrt special-case tests are the main signals.
