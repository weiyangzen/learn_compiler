# Research: sources/rust/tests/assembly-llvm/x86_64-no-jump-tables.rs

## Purpose

`sources/rust/tests/assembly-llvm/x86_64-no-jump-tables.rs` is a assembly-output compiletest fixture. Test that jump tables are (not) emitted when the `-Cjump-tables=no` flag is (not) set. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `bar1`, `bar2`, `bar3`, `bar4`, `bar5`, `bar6`, `foo`. Crate attributes/features: `crate_type = "lib"`. The file carries 1 FileCheck-style expectation lines; prefixes `CHECK-LABEL`; notable checked labels/symbols `foo`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `bar1`, `bar2`, `bar3`, `bar4`, `bar5`, `bar6`, `foo`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are Rust compiler test harness, rustc codegen, and LLVM/FileCheck output matching.

## Integration Points

It integrates with the Rust compiletest suite as a assembly comparison case. The symbols `bar1`, `bar2`, `bar3`, `bar4`, `bar5`, `bar6` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: assembly text is sensitive to LLVM instruction selection, register allocation, and target syntax changes; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `revisions: unset set`; `assembly-output: emit-asm`; `compile-flags: -Copt-level=3`; `[set] compile-flags: -Cjump-tables=no`; `only-x86_64`; `ignore-sgx`. The file carries 1 FileCheck-style expectation lines; prefixes `CHECK-LABEL`; notable checked labels/symbols `foo`. Expected signal is successful rustc assembly emission followed by FileCheck matching on target assembly.
