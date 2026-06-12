# Research: sources/rust/library/stdarch/crates/core_arch/src/nvptx/mod.rs

## Purpose

`nvptx/mod.rs` exposes experimental NVPTX intrinsics for Rust's stdarch layer. It provides CUDA-like thread, block, and grid query functions, block synchronization, trap/assert/system-call bindings, and re-exports packed half-precision SIMD support from `packed.rs`.

## Important APIs and Data Structures

- `mod packed` and `pub use packed::*` publish NVPTX packed data types and operations under the unstable `stdarch_nvptx` feature.
- NVVM special-register bindings include `syncthreads`, `block_dim_{x,y,z}`, `block_idx_{x,y,z}`, `grid_dim_{x,y,z}`, and `thread_idx_{x,y,z}` through `#[link_name = "llvm.nvvm..."]` externs.
- Public wrappers `_syncthreads`, `_block_dim_x`, `_block_dim_y`, `_block_dim_z`, `_block_idx_x`, `_block_idx_y`, `_block_idx_z`, `_grid_dim_x`, `_grid_dim_y`, `_grid_dim_z`, `_thread_idx_x`, `_thread_idx_y`, and `_thread_idx_z` expose those externs as inline unsafe Rust functions.
- `trap() -> !` aborts through `crate::intrinsics::abort()` to generate a trap-like terminating path.
- CUDA syscall declarations expose `vprintf`, `malloc`, and `free`; `__assert_fail` wraps the internal `__assertfail` syscall and fixes `char_size` to `1`.
- `crate::ffi::c_void` is used for untyped syscall pointers.

## Control Flow

The public register-query wrappers are one-step calls into LLVM NVVM intrinsics. `_syncthreads` directly calls `llvm.nvvm.barrier0` and includes shared documentation explaining convergent-intrinsic constraints.

The syscall section has no Rust-side logic except for `__assert_fail`, which forwards `message`, `file`, `line`, and `function` to `__assertfail` with the required single-byte character size. `trap` never returns because it delegates to the compiler abort intrinsic.

## Dependencies

- LLVM NVVM intrinsics supply the low-level implementation for barriers and special-register reads.
- CUDA device system calls provide `vprintf`, `malloc`, `free`, and `__assertfail`.
- `crate::ffi::c_void` supplies C-compatible opaque pointers for syscall declarations.
- `../amdgpu/intrinsic_is_convergent.md` is reused as inline documentation for `_syncthreads`.
- `packed.rs` is a sibling module and expands this module's public API through re-export.

## Integration Points

This module is compiled by `core_arch/src/mod.rs` when `target_arch = "nvptx64"` or during documentation builds, and it is re-exported as `core::arch::nvptx`.

The functions are designed to match CUDA's programming model: block dimensions, block indices, grid dimensions, and thread indices map to PTX special registers; `vprintf`, device heap `malloc`/`free`, and assertion failure map to CUDA runtime-visible device syscalls.

## Risks

- All public functions are unsafe or extern syscalls because they depend on NVPTX execution context, raw pointers, device runtime availability, or synchronization rules.
- `_syncthreads` is convergent: moving it across control-flow boundaries or calling it non-uniformly can deadlock or produce invalid GPU behavior.
- Syscall pointers and allocation lifetimes are CUDA-specific. Double-free, invalid `vprintf` argument layouts, or using device heap memory beyond its intended context can cause undefined behavior.
- The module is unstable under `stdarch_nvptx`, so API names and semantics can change.
- Backend link names are tightly coupled to LLVM/NVVM. A rename or lowering change in LLVM can break code generation.

## Test and Build Signals

- Build signals include successful compilation for `nvptx64` with the `stdarch_nvptx` feature gate and successful documentation builds.
- Codegen checks should confirm calls lower to the intended `llvm.nvvm.*` intrinsics and CUDA device symbols.
- Runtime validation requires an NVPTX/CUDA environment because host unit tests cannot execute these device intrinsics meaningfully.
- I did not run tests for this research pass. A useful follow-up would be an NVPTX compile/codegen check plus a small CUDA-kernel smoke test for thread/block index reads and `__assert_fail` behavior.
