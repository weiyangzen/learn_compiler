# Research: sources/rust/tests/ui/asm/s390x/bad-reg.rs

## Purpose
This UI test fixture exercises inline/global assembly parsing, validation, target gating, and codegen-facing diagnostics in `bad-reg.rs`. Its local comment context identifies the scenario as: "Unsupported registers".

## Important APIs/Data Structures
Declared items include `f`, `i64x2`. Important impl targets include `Copy for i64x2`. Assembly-facing structures include templates, operands, labels, register classes, options, `sym`/`const` operands, or companion assembler directives.

## Control Flow
The fixture defines helper functions (`f`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `revisions: s390x s390x_vector`
- `[s390x] compile-flags: --target s390x-unknown-linux-gnu -C target-feature=-vector`
- `[s390x] needs-llvm-components: systemz`
- `[s390x_vector] compile-flags: --target s390x-unknown-linux-gnu -C target-feature=+vector`
- `[s390x_vector] needs-llvm-components: systemz`
- `ignore-backends: gcc`
- `#![crate_type = "rlib"]`
- `#![feature(no_core, repr_simd)]`
- `#![no_core]`
- `#![allow(non_camel_case_types)]`
- `extern crate minicore`
- `use minicore::*`
- `asm!`

## Integration Points
It integrates with compiletest through explicit `//@ compile-flags` settings that select compiler modes. Revision directives make one source participate in multiple expected-output scenarios.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression.

## Test/Build Signals
Compiletest directives: revisions: s390x s390x_vector; [s390x] compile-flags: --target s390x-unknown-linux-gnu -C target-feature=-vector; [s390x] needs-llvm-components: systemz; [s390x_vector] compile-flags: --target s390x-unknown-linux-gnu -C target-feature=+vector; [s390x_vector] needs-llvm-components: systemz; ignore-backends: gcc. Inline diagnostic markers: ERROR=57. The expected build signal is matching compiler diagnostics.
