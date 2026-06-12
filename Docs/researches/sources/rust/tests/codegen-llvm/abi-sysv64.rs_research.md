# Research: sources/rust/tests/codegen-llvm/abi-sysv64.rs

## Purpose

`sources/rust/tests/codegen-llvm/abi-sysv64.rs` is a LLVM IR codegen compiletest fixture. Checks if the correct annotation for the sysv64 ABI is passed to llvm. Also checks that the abi-sysv64 feature gate allows usage of the sysv64 abi. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `has_sysv64_abi`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `crate_type = "lib"`, `no_core`, `feature(abi_x86_interrupt, no_core, lang_items)`. The file carries 1 FileCheck-style expectation lines; prefixes `CHECK`; notable checked labels/symbols `has_sysv64_abi`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `has_sysv64_abi`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; LLVM target components `x86`; targets `x86_64-unknown-linux-gnu`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `has_sysv64_abi` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `needs-llvm-components: x86`; `compile-flags: -C no-prepopulate-passes --target=x86_64-unknown-linux-gnu -Copt-level=0`. The file carries 1 FileCheck-style expectation lines; prefixes `CHECK`; notable checked labels/symbols `has_sysv64_abi`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
