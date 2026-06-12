# Research: sources/rust/tests/codegen-llvm/backchain.rs

## Purpose

`sources/rust/tests/codegen-llvm/backchain.rs` is a LLVM IR codegen compiletest fixture. This fixture exercises Rust compiler code generation for backchain and checks the emitted output against stable patterns. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `test_backchain`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `crate_type = "lib"`, `feature(no_core, lang_items)`, `no_core`. The file carries 2 FileCheck-style expectation lines; prefixes `CHECK`; notable checked labels/symbols `test_backchain`, `attributes`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `test_backchain`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; LLVM target components `systemz`; targets `s390x-unknown-linux-gnu`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `test_backchain` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `compile-flags: -Copt-level=3 --crate-type=lib --target=s390x-unknown-linux-gnu -Ctarget-feature=+backchain`; `needs-llvm-components: systemz`. The file carries 2 FileCheck-style expectation lines; prefixes `CHECK`; notable checked labels/symbols `test_backchain`, `attributes`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
