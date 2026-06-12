# Research: sources/rust/compiler/rustc_codegen_gcc/tests/lang_tests.rs

## Purpose

`lang_tests.rs` is the main lang_tester harness for rustc_codegen_gcc's local compile and run fixtures. It compiles `tests/compile` once and `tests/run` in both debug and release profiles, optionally targeting m68k through a VM/chroot runner.

## Important APIs/Data Structures

Important APIs and data structures are `compile_and_run_cmds`, `BuildMode`, `TestMode`, `build_test_runner`, `compile_tests`, `run_tests`, and `main`. The harness builds `rustc` command lines with `-Zcodegen-backend`, custom `--sysroot`, `mini_core`, optional `CG_GCC_TEST_TARGET`, optional `TEST_FLAGS`, and profile-specific codegen flags.

## Control Flow

`main` creates a temp directory and current-directory string, then calls compile and run test builders. `build_test_runner` filters `.rs` files, extracts leading comment expectations, constructs rustc compiler commands, optionally adds target/linker and sanitizer/optimization flags, and returns command sequences. Cross-target runs copy executables into `vm/home` and invoke `sudo chroot vm qemu-m68k-static`.

## Dependencies

Dependencies include `lang_tester`, `tempfile`, `std::process::Command`, environment variables `CG_GCC_TEST_TARGET`, `CG_GCC_VM_DIR`, and compile-time `TEST_FLAGS`. It also depends on the backend dylib path, built sysroot path, `mini_core` rlib, and optional m68k cross toolchain.

## Integration Points

This harness is the integration point for most local GCC backend smoke tests. It connects the source fixtures' comment-based expectations to actual rustc invocations using the backend under test.

## Risks

Risks include hard-coded paths, feature-gated filtering differences, cross-runner assumptions requiring sudo/chroot/qemu, and environment variables that can accidentally change coverage. Debug sanitizer flags also differ between host and m68k.

## Test/Build Signals

Signals are successful execution of all selected compile and run fixtures in debug and release modes. Harness-level failures often appear as missing backend dylib/sysroot, bad target linker, unparseable test comments, or VM copy/run command failures.
