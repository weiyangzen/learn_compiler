# Research: sources/rust/tests/ui/lint/lint-gpu-kernel.rs

## Purpose
lint-gpu-kernel.rs is a check-pass UI test for Rust UI lint coverage. It exercises warnings, check_pass behavior, command-line lint levels using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- crate attributes: #![feature(no_core, abi_gpu_kernel)], #![no_core], #![crate_type = "lib"]
- item attributes: #[unsafe(no_mangle)], #[unsafe(no_mangle)], #[unsafe(no_mangle)], #[unsafe(no_mangle)], #[unsafe(no_mangle)], #[unsafe(no_mangle)], plus 5 more
- referenced APIs/types: extern
- declared items: extern crate minicore, use minicore, fn ret_empty, fn ret_never, fn arg_i32, fn arg_ptr, plus 2 more

## Control Flow
- Source-level flow centers on looping/control-flow constructs, unsafe blocks or unsafe items, FFI declarations, constant/static item handling.
- Key declarations encountered by the compiler include extern crate minicore, use minicore, fn ret_empty, fn ret_never, fn arg_i32, fn arg_ptr, plus 2 more.
- The first diagnostic expectation is `//~^ WARN passing type \`()\` to a function with "gpu-kernel" ABI may have unexpected behavior`, anchoring the lint flow for this test.

## Dependencies
- imports: use minicore::*
- extern crates/items: extern crate minicore
- feature gates: no_core, abi_gpu_kernel
- standard library/core APIs are referenced directly

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Inline `//~` annotations bind this source to expected lint diagnostics and notes.

## Risks
- expected-diagnostic comments are span-sensitive and can fail when lint wording or emission sites change
- command-line lint caps/levels must stay aligned with crate attributes

## Test/Build Signals
- UI directives: //@ check-pass; //@ ignore-backends: gcc; //@ revisions: amdgpu nvptx; //@ add-minicore; //@ edition: 2024; //@[amdgpu] compile-flags: --target amdgcn-amd-amdhsa -Ctarget-cpu=gfx900; //@[amdgpu] needs-llvm-components: amdgpu; //@[nvptx]  compile-flags: --target nvptx64-nvidia-cuda; plus 1 more
- Expected diagnostics: WARN=9
- Revisioned test; outcomes may differ across named configurations.
