# Research: sources/rust/library/compiler-builtins/builtins-test-intrinsics/src/main.rs

## Purpose

This no-std, no-main binary verifies that `compiler_builtins` provides the runtime intrinsic symbols LLVM may lower operations into. It is mostly a link test: if an intrinsic is missing, the binary fails to link.

## Important APIs/Data Structures

The `intrinsics` module defines many small functions that perform casts, arithmetic, comparisons, shifts, division, modulo, and multiplication over f16/f32/f64/f128 and integer types. ARM EABI names are used for many functions with comments indicating the generic intrinsic names. `run` calls these functions through `core::hint::black_box`. Platform glue includes `main` for non-thumb, `_start` for thumb, AEABI unwind stubs, `_Unwind_Resume`, `eh_personality`, and MinGW unwinding stubs.

## Control Flow

Compilation enables unstable f16/f128/lang-item features and links the local `compiler_builtins` crate to force use of the tested implementation rather than the sysroot copy. At runtime, `main` or `_start` invokes `run`, which black-boxes representative calls so LLVM must generate or reference the relevant operations. A small destructor path ensures drop/unwind-related symbols are also touched.

## Dependencies

The file depends on `compiler_builtins`, a local `panic_handler`, build-script-emitted cfgs such as `f16_enabled` and `f128_enabled`, and platform libraries (`c` on many non-thumb/non-Windows targets, `kernel32`/`msvcrt` on Windows). It uses unstable language features because this is a compiler runtime validation binary.

## Integration Points

The file integrates with `builtins-test-intrinsics/Cargo.toml`, its build script, the shim compiler-builtins manifest, and target-specific CI/manual builds. It protects symbol availability for compiler lowering, including ARM AEABI aliases and f128 PowerPC naming caveats.

## Risks

Because the functions rely on LLVM lowering decisions, optimizer or codegen changes can alter which symbols are referenced. Some functions intentionally use operations only to trigger linking, not to test semantic correctness. Platform stubs must match linker expectations; missing or wrong unwinding symbols can fail builds unrelated to arithmetic intrinsics.

## Test/Build Signals

A successful link is the primary signal. Running the binary adds a basic smoke check that the generated calls execute without trapping for the chosen inputs. Missing intrinsic implementations, wrong unmangled symbol names, or unsupported f16/f128 cfgs surface as compile or link failures.
