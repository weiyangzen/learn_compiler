# Research: sources/rust/tests/ui/linkage-attr/unstable-flavor.rs

## Purpose
Confirms unstable native link flavors require the right feature gate and produce targeted diagnostics when used on stable syntax paths. This source is a linkage attribute validation test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![feature(no_core)], #![no_core]

## Control Flow
- Compiletest first applies directives such as revisions: bpf ptx, [bpf] compile-flags: --target=bpfel-unknown-none -C linker-flavor=bpf --crate-type=rlib, [bpf] needs-llvm-components: bpf, [ptx] compile-flags: --target=nvptx64-nvidia-cuda -C linker-flavor=ptx --crate-type=rlib, [ptx] needs-llvm-components: nvptx.
- The same source is compiled under multiple revisions, so `cfg`/`cfg_attr` branches select different attributes or command-line expectations.
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.

## Dependencies
- No project-local dependencies are visible in this file; it relies on the Rust compiler test harness and standard compiler prelude behavior.

## Integration Points
- Revision names are public integration points because they drive `cfg` values and expected stderr/run outcomes.
- The test is sensitive to how rustc translates attributes or `-C` options into native linker arguments.

## Risks
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.

## Test/Build Signals
- Compiletest directives: revisions: bpf ptx, [bpf] compile-flags: --target=bpfel-unknown-none -C linker-flavor=bpf --crate-type=rlib, [bpf] needs-llvm-components: bpf, [ptx] compile-flags: --target=nvptx64-nvidia-cuda -C linker-flavor=ptx --crate-type=rlib, [ptx] needs-llvm-components: nvptx.
- Expected diagnostics include //[bpf]~? ERROR the linker flavor `bpf` is unstable, //[ptx]~? ERROR the linker flavor `ptx` is unstable.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
