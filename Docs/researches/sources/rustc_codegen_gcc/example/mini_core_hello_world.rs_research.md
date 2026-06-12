# Research: sources/rustc_codegen_gcc/example/mini_core_hello_world.rs

## Purpose
This no-core binary is the main runtime regression test for the minimal `mini_core` environment and a broad set of backend codegen features.

## Important APIs/Data Structures
It defines a `Termination` lang item, `start`, assertion macros, trait-object support through `SomeTrait`, drop-test structures, `Unique`, `MaybeUninit` usage, extern libc and pthread bindings, TLS state, niche-layout enums `E1` and `E2`, and many intrinsic calls.

## Control Flow
The `start` lang item prints argv entries for the expected three-argument test invocation, calls `main`, and reports. `main` exercises C varargs, string/slice casts, `Box`, trait objects, bitreverse/bswap, `size_of_val`, `align_of_val`, `needs_drop`, unsizing, never-type paths, drop order, const function pointers, slice subslice matching, closure-to-fn coercion, weak-link declarations, float saturation casts, static references, niche behavior, extern type pointer casts, and TLS via pthreads when not in JIT mode.

## Dependencies
It depends on `mini_core`, libc, pthreads, nightly no-core/lang-item features, thread-local support, extern types, weak linkage declarations, and target-specific cfgs for pointer size checks.

## Integration Points
`mini_tests` compiles it as a binary and runs it with arguments `abc bcd`. It complements `example.rs` by executing many of the backend features under test.

## Risks
The file intentionally contains target-specific assumptions, such as `pthread_attr_t` layout and trait object size checks for x86_64 and m68k. Some tests are disabled or cfg-gated, indicating known backend limitations. Because it is no-core, runtime stubs are minimal and not representative of full std behavior.

## Test/Build Signals
Expected behavior is a successful binary run that prints several messages and exits zero. Assertion failures, aborts, or linkage errors point at regressions in ABI, intrinsics, DST metadata, TLS, enum niche layout, varargs, or runtime support.
