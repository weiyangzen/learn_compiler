# Research: sources/rust/tests/ui/asm/powerpc/bad-reg.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `bad-reg.rs`. Its local comment context identifies the scenario as: "Unsupported registers".

## Important APIs/Data Structures
Declared items include `f`, `i32x4`, `i64x2`. Important impl targets include `Copy for i32x4`, `Copy for i64x2`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
The fixture defines helper functions (`f`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `revisions: powerpc powerpc64 powerpc64le aix64 powerpcspe`
- `[powerpc] compile-flags: --target powerpc-unknown-linux-gnu`
- `[powerpc] needs-llvm-components: powerpc`
- `[powerpc64] compile-flags: --target powerpc64-unknown-linux-gnu`
- `[powerpc64] needs-llvm-components: powerpc`
- `[powerpc64le] compile-flags: --target powerpc64le-unknown-linux-gnu`
- `[powerpc64le] needs-llvm-components: powerpc`
- `[aix64] compile-flags: --target powerpc64-ibm-aix`
- `[aix64] needs-llvm-components: powerpc`
- `[powerpcspe] compile-flags: --target powerpc-unknown-linux-gnuspe`
- `[powerpcspe] needs-llvm-components: powerpc`
- `ignore-backends: gcc`
- `#![crate_type = "rlib"]`
- `#![feature(no_core, repr_simd, asm_experimental_arch)]`
- `#![no_core]`
- `#![allow(non_camel_case_types)]`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes. Revision directives make one source participate in multiple expected-output scenarios.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: revisions: powerpc powerpc64 powerpc64le aix64 powerpcspe; [powerpc] compile-flags: --target powerpc-unknown-linux-gnu; [powerpc] needs-llvm-components: powerpc; [powerpc64] compile-flags: --target powerpc64-unknown-linux-gnu; [powerpc64] needs-llvm-components: powerpc; [powerpc64le] compile-flags: --target powerpc64le-unknown-linux-gnu; [powerpc64le] needs-llvm-components: powerpc; [aix64] compile-flags: --target powerpc64-ibm-aix; [aix64] needs-llvm-components: powerpc; [powerpcspe] compile-flags: --target powerpc-unknown-linux-gnuspe. Inline diagnostic markers: ERROR=138. The expected build signal is matching compiler diagnostics.
