# Research: sources/rust/tests/run-make/simd-ffi/simd.rs

## Purpose
This Rust source fixture participates in the `simd-ffi` run-make scenario, providing Rust items, entry points, or crate metadata that the local harness compiles, documents, links, or inspects. The source is 88 line(s), so the report treats both content and fixture placement as meaningful.

## Important APIs/Data Structures
- Rust functions/entry points declared here: `vsqrt`, `foo`, `integer`, `bar`.
- Named types/constants/statics include `f32x4`, `i32x4`, `PointeeSized`, `MetaSized`, `Sized`, `Copy`.
- Module declarations include `marker`.
- Compiler/test-facing attributes include `derive(Copy)`, `repr(simd)`, `link_name = "llvm.sqrt.v4f32"`, `cfg(all(any(target_arch = "x86", target_arch = "x86-64"), target_feature = "sse2"))`, `link_name = "llvm.x86.sse2.psll.d"`, `cfg(target_arch = "arm")`, `link_name = "llvm.arm.neon.vmaxs.v4i32"`, `cfg(target_arch = "aarch64")`, `link_name = "llvm.aarch64.neon.smax.v4i32"`, `cfg(not(any( all(any(target_arch = "x86", target_arch = "x86-64"), target_feature = "sse2"), target_arch = "arm", target_arch = "aarch64" )))`, `link_name = "llvm.smax.v4i32"`, `lang = "pointee_sized"`, `lang = "meta_sized"`, `lang = "sized"`, `... 4 more`.
- Macro invocations visible in the file include `macro_rules!`.

## Control Flow
- Control enters through the declared Rust item(s) `vsqrt`, `foo`, `integer`, `bar`, either from the harness, rustdoc, the linker, doctests, or another listed fixture.
- Extern blocks cross the Rust/native boundary and make link-time symbol resolution part of the flow.
- Macro expansion is part of the effective flow through `macro_rules!`.

## Dependencies
- Tool dependency signaled in source text: `rustc`.
- Compiler behavior is influenced by attributes such as `derive(Copy)`, `repr(simd)`, `link_name = "llvm.sqrt.v4f32"`, `cfg(all(any(target_arch = "x86", target_arch = "x86-64"), target_feature = "sse2"))`, `link_name = "llvm.x86.sse2.psll.d"`, `cfg(target_arch = "arm")`, `link_name = "llvm.arm.neon.vmaxs.v4i32"`, `cfg(target_arch = "aarch64")`.

## Integration Points
- This file integrates with the `simd-ffi` run-make case through the local `rmake.rs` harness or through sibling crate/native references in the same listed directory.

## Risks
- Small fixture changes can alter symbol names, metadata, diagnostics, or generated documentation in ways the harness expects to remain stable.
- Unsafe/extern declarations rely on exact ABI and symbol spelling; mismatches surface as link or runtime failures.
- Feature-gated code is intentionally unstable and may need harness updates as compiler gates evolve.

## Test/Build Signals
- Successful compilation, rustdoc rendering, metadata emission, or symbol inspection by the harness is the relevant signal.
