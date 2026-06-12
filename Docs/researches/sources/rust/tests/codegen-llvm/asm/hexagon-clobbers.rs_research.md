# Research: sources/rust/tests/codegen-llvm/asm/hexagon-clobbers.rs

## Purpose

`sources/rust/tests/codegen-llvm/asm/hexagon-clobbers.rs` is a LLVM IR codegen compiletest fixture. This fixture exercises inline or global assembly lowering for hexagon clobbers and checks the emitted LLVM IR constraints or assembly integration. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `flags_clobber`, `no_clobber`, `p0_clobber`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `crate_type = "rlib"`, `feature(no_core, asm_experimental_arch)`, `no_core`. The file carries 6 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `flags_clobber`, `call`, `no_clobber`, `p0_clobber`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `flags_clobber`, `no_clobber`, `p0_clobber`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; Rust inline/global assembly support; LLVM target components `hexagon`; targets `hexagon-unknown-linux-musl`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `flags_clobber`, `no_clobber`, `p0_clobber` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `revisions: hexagon`; `[hexagon] compile-flags: --target hexagon-unknown-linux-musl`; `[hexagon] needs-llvm-components: hexagon`; `compile-flags: -Zmerge-functions=disabled`. The file carries 6 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`; notable checked labels/symbols `flags_clobber`, `call`, `no_clobber`, `p0_clobber`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
