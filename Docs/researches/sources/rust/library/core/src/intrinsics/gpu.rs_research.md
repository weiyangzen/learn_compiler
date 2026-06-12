# Research: sources/rust/library/core/src/intrinsics/gpu.rs

## Purpose

`intrinsics/gpu.rs` declares unstable GPU-target intrinsics for dynamic workgroup memory and AMDGPU dispatch metadata.

## Important APIs and Data Structures

- `gpu_launch_sized_workgroup_mem<T>() -> *mut T` returns a pointer to launch-sized workgroup memory on `amdgpu` and `nvptx64`.
- `amdgpu_dispatch_ptr() -> *const ()` returns the HSA kernel dispatch packet pointer on `amdgpu`.

## Control Flow

Both functions are intrinsic declarations with no Rust body. Calls lower through rustc/codegen to target-specific GPU operations.

## Dependencies

The file depends on `#[rustc_intrinsic]`, `#[rustc_nounwind]`, target `cfg`s for `amdgpu` and `nvptx64`, and the unstable `gpu_intrinsics` feature family.

## Integration Points

GPU kernels use these APIs to access dynamic shared/local memory and AMD dispatch metadata. They map to concepts known as CUDA/HIP dynamic shared memory, OpenCL/SYCL local memory, GLSL shared memory, and DirectX groupshared memory.

## Risks

Returned workgroup memory aliases across all calls in a workgroup regardless of `T`; users must manage layout, alignment, bounds, and synchronization. The allocation size is a launch-time property unrelated to `T`. Dispatch packet layout is intentionally opaque to rustc, so callers must cast according to the HSA specification.

## Test and Build Signals

Signals include target-specific compile tests for `amdgpu` and `nvptx64`, codegen checks that intrinsics lower correctly, and GPU runtime tests validating workgroup memory alignment, aliasing, and dispatch pointer availability.
