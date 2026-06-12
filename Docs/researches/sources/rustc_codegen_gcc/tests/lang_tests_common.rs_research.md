# Research: sources/rustc_codegen_gcc/tests/lang_tests_common.rs

## Purpose

This file factors common language-test runner logic for test crates that choose one profile and run `tests/run` fixtures.

## Important APIs and Data Structures

Important APIs are `Profile`, `main_inner`, `LangTester`, `TempDir`, rust file filters, `TEST_FLAGS`, `CG_GCC_TEST_TARGET`, and the generated compiler/runtime `Command` pairs.

## Control Flow

`main_inner` creates a temp directory, builds rustc invocations for each `tests/run/*.rs` file, applies debug or release flags, optionally configures m68k cross compilation, and returns either local runtime commands or qemu chroot copy/run commands.

## Dependencies

It depends on rustc, the GCC backend shared library, build sysroot, mini_core, libc/ubsan for native debug, qemu/sudo/chroot for cross-target runs, `lang_tester`, and `tempfile`.

## Integration Points

It integrates with profile-specific language-test binaries and shares the fixture comment extraction convention with `lang_tests.rs`.

## Risks

Risks include target-path assumptions, duplicated filtering behavior, stale sanitizer flags, and profile-specific command differences that make failures hard to compare.

## Test and Build Signals

Signals are successful lang-test execution for `Profile::Debug` or `Profile::Release`, with expected compiler and runtime statuses from fixture headers.
