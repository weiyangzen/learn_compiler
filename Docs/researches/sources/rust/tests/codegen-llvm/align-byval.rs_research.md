# Research: sources/rust/tests/codegen-llvm/align-byval.rs

## Purpose

`sources/rust/tests/codegen-llvm/align-byval.rs` is a LLVM IR codegen compiletest fixture. Tests that `byval` alignment is properly specified (#80127). The only targets that use `byval` are m68k, x86-64, and x86. Note also that Windows mandates a by-ref ABI here, so it does not use byval. This struct can be represented as a pair, so it exercises the OperandValue::Pair codepath in `codegen_argument`. This struct cannot be represented as an immediate, so it exercises the OperandValue::Ref codepath in `codegen_argument`. On i686-windows, this is passed on stack using `byval` On i686-windows, this is passed. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `call_na1`, `call_na2`, `call_fa4`, `call_na8`, `call_fa8`, `call_lfa8`, `call_wfa8`, `call_tfa8`, `call_fa16`, `natural_align_1`, `natural_align_2`, `force_align_4`, `natural_align_8`, `force_align_8`, `lower_fa8`, `wrapped_fa8`, `transparent_fa8`, `force_align_16`. Types/data structures: `struct NaturalAlign1`, `struct NaturalAlign2`, `struct ForceAlign4`, `struct NaturalAlign8`, `struct ForceAlign8`, `struct LowerFA8`, `struct WrappedFA8`, `struct TransparentFA8`, `struct ForceAlign16`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `feature(no_core)`, `crate_type = "lib"`, `no_std`, `no_core`. The file carries 25 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `call_na1`, `start`, `call_na2`, `call_fa4`, `call`, `call_na8`, `call_fa8`, `call_lfa8`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `call_na1`, `call_na2`, `call_fa4`, `call_na8`, `call_fa8`, `call_lfa8`, `call_wfa8`, `call_tfa8`, `call_fa16`, `natural_align_1`, `natural_align_2`, `force_align_4`, `natural_align_8`, `force_align_8`, and 4 more; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; LLVM target components `m68k`, `x86`; targets `m68k-unknown-linux-gnu`, `x86_64-unknown-linux-gnu`, `x86_64-pc-windows-msvc`, `i686-unknown-linux-gnu`, `i686-pc-windows-msvc`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `call_na1`, `call_na2`, `call_fa4`, `call_na8`, `call_fa8`, `call_lfa8` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `revisions:m68k x86_64-linux x86_64-windows i686-linux i686-windows`; `compile-flags: -Copt-level=1 -Cno-prepopulate-passes`; `[m68k] compile-flags: --target m68k-unknown-linux-gnu`; `[m68k] needs-llvm-components: m68k`; `[x86_64-linux] compile-flags: --target x86_64-unknown-linux-gnu`; `[x86_64-linux] needs-llvm-components: x86`; `[x86_64-windows] compile-flags: --target x86_64-pc-windows-msvc`; `[x86_64-windows] needs-llvm-components: x86`; `[i686-linux] compile-flags: --target i686-unknown-linux-gnu`; `[i686-linux] needs-llvm-components: x86`; `[i686-windows] compile-flags: --target i686-pc-windows-msvc`; and 1 more. The file carries 25 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `call_na1`, `start`, `call_na2`, `call_fa4`, `call`, `call_na8`, `call_fa8`, `call_lfa8`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
