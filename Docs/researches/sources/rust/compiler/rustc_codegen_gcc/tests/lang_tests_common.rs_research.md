# Research: sources/rust/compiler/rustc_codegen_gcc/tests/lang_tests_common.rs

## Purpose

`lang_tests_common.rs` is shared harness code for lang-test binaries that run `tests/run` under one selected profile. It is an earlier/common version of the command construction logic used by specific debug or release test crates.

## Important APIs/Data Structures

Important APIs are the `Profile` enum and `main_inner(profile)`. The function creates a temp dir, filters `.rs` tests, extracts leading comment metadata, builds `rustc` commands with backend/sysroot/mini_core flags, applies optional target and `TEST_FLAGS`, and appends either sanitizer/debug flags or release optimization flags.

## Control Flow

`main_inner` configures `LangTester::new()`, maps each test source to compiler and runtime commands, and switches runtime execution between direct host execution and a m68k VM/chroot path based on `CG_GCC_TEST_TARGET`.

## Dependencies

Dependencies include `lang_tester`, `tempfile`, `std::process::Command`, environment variables, the built `librustc_codegen_gcc.so`, the build sysroot, `target/out/libmini_core.rlib`, optional m68k linker, and optional qemu/chroot setup.

## Integration Points

The file integrates reusable test harness behavior with profile-specific test binaries, reducing duplication for debug and release lang-test runners.

## Risks

Risks mirror the main harness: path assumptions, cross-runner setup, feature-gated filtering, and sanitizer/linker availability. Because it is common code, a bad change can invalidate many run fixtures at once.

## Test/Build Signals

Signals are successful host and optional cross-target runs for `tests/run` under the selected profile, plus correct parsing of fixture headers into LangTester expectations.
