# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_machine.h

Source group: `group-007402-b59e3bed9d39`
Grouped report: `Docs/researches/groups/group-007402-b59e3bed9d39_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_machine.h`
- Purpose: low-level platform abstraction for yielding, fences, pause instructions, bit operations, and floating-point control environment capture/restore.
- Important symbols: `yield`, `atomic_fence_seq_cst`, `machine_pause`, `machine_log2`, `machine_reverse_bits`, `cpu_ctl_env`, and the `gnu_builtins`/`msvc_intrinsics` helpers.
- Dependencies/integration: feeds `_utils.h` primitives like `log2`, backoff, and bit reversal. It also bridges platform FPU state management into scheduler/runtime code.
- Configuration: many architecture/compiler branches (`_WIN32`, x86/x64, ARM, GCC/Clang/MSVC, `__TBB_CPU_CTL_ENV_PRESENT`, `TBB_USE_CLANG_BITREVERSE_BUILTINS`). Some paths use inline asm or compiler intrinsics.
- ABI/implementation notes: `cpu_ctl_env` shape differs by platform; fallback implementation heap-allocates `fenv_t` via exported runtime allocators.
- Risks: correctness depends on exact target/compiler macros. The low-level asm/intrinsic branches are ABI-sensitive and hard to test exhaustively; the fallback `fenv` path adds allocation and copy semantics that differ materially from register-based implementations.
