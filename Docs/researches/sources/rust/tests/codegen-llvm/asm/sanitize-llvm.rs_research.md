# Research: sources/rust/tests/codegen-llvm/asm/sanitize-llvm.rs

## Purpose

`sources/rust/tests/codegen-llvm/asm/sanitize-llvm.rs` is a LLVM IR codegen compiletest fixture. FIXME(nagisa): remove the flags below once all targets support `asm!`. Verify we sanitize the special tokens for the LLVM inline-assembly, ensuring people won't inadvertently rely on the LLVM-specific syntax and features. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `we_escape_dollar_signs`, `we_escape_escapes_too`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `no_core`, `feature(no_core)`, `crate_type = "rlib"`. The file carries 2 FileCheck-style expectation lines; prefixes `CHECK`; notable checked labels/symbols `call`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `we_escape_dollar_signs`, `we_escape_escapes_too`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; Rust inline/global assembly support; LLVM target components `x86`; targets `x86_64-unknown-linux-gnu`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `we_escape_dollar_signs`, `we_escape_escapes_too` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `compile-flags: --target x86_64-unknown-linux-gnu -Copt-level=0`; `needs-llvm-components: x86`. The file carries 2 FileCheck-style expectation lines; prefixes `CHECK`; notable checked labels/symbols `call`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
