# Research: sources/rust/tests/codegen-llvm/branch-protection.rs

## Purpose

`sources/rust/tests/codegen-llvm/branch-protection.rs` is a LLVM IR codegen compiletest fixture. Test that the correct module flags are emitted with different branch protection flags. A basic test function. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `test`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `crate_type = "lib"`, `feature(no_core, lang_items)`, `no_core`. The file carries 62 FileCheck-style expectation lines; prefixes `CHECK`, `BTI`, `GCS`, `PACRET`, `PACRET-SAME`, `LEAF`, `LEAF-SAME`, `BKEY`; notable checked labels/symbols `test`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `test`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; LLVM target components `aarch64`; targets `aarch64-unknown-linux-gnu`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `test` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `revisions: BTI GCS PACRET LEAF BKEY PAUTHLR PAUTHLR_BKEY PAUTHLR_LEAF PAUTHLR_BTI NONE`; `needs-llvm-components: aarch64`; `[BTI] compile-flags: -Z branch-protection=bti`; `[GCS] compile-flags: -Z branch-protection=gcs`; `[PACRET] compile-flags: -Z branch-protection=pac-ret`; `[LEAF] compile-flags: -Z branch-protection=pac-ret,leaf`; `[BKEY] compile-flags: -Z branch-protection=pac-ret,b-key`; `[PAUTHLR] compile-flags: -Z branch-protection=pac-ret,pc`; `[PAUTHLR_BKEY] compile-flags: -Z branch-protection=pac-ret,pc,b-key`; `[PAUTHLR_LEAF] compile-flags: -Z branch-protection=pac-ret,pc,leaf`; `[PAUTHLR_BTI] compile-flags: -Z branch-protection=bti,pac-ret,pc`; and 1 more. The file carries 62 FileCheck-style expectation lines; prefixes `CHECK`, `BTI`, `GCS`, `PACRET`, `PACRET-SAME`, `LEAF`, `LEAF-SAME`, `BKEY`; notable checked labels/symbols `test`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
