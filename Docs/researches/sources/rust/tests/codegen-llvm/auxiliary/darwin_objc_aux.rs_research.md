# Research: sources/rust/tests/codegen-llvm/auxiliary/darwin_objc_aux.rs

## Purpose

`sources/rust/tests/codegen-llvm/auxiliary/darwin_objc_aux.rs` is a LLVM IR codegen compiletest fixture. This fixture exercises Rust compiler code generation for darwin objc aux and checks the emitted output against stable patterns.

## Important APIs/Data Structures

Functions/entry points: `inline_get_object_class`, `inline_get_alloc_selector`, `never_inline_get_string_class`, `never_inline_get_init_selector`. Imports/includes: `std::os::darwin::objc`. Crate attributes/features: `crate_type = "lib"`, `feature(darwin_objc)`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `inline_get_object_class`, `inline_get_alloc_selector`, `never_inline_get_string_class`, `never_inline_get_init_selector`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `std::os::darwin::objc`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `inline_get_object_class`, `inline_get_alloc_selector`, `never_inline_get_string_class`, `never_inline_get_init_selector` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

No explicit compiletest directives are embedded in the file; it relies on the surrounding test suite defaults. There are no direct FileCheck expectations in this source; success is primarily compile/build completion or use by dependent tests. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
