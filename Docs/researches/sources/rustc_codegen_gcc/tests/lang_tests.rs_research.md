# Research: sources/rustc_codegen_gcc/tests/lang_tests.rs

## Purpose

This standalone test runner discovers compile and run fixtures for rustc_codegen_gcc and executes them through `lang_tester` in debug and release modes.

## Important APIs and Data Structures

Important APIs and data structures are `compile_and_run_cmds`, `BuildMode`, `TestMode`, `build_test_runner`, `LangTester`, `TempDir`, `Command`, `CG_GCC_TEST_TARGET`, `CG_GCC_VM_DIR`, and optional `TEST_FLAGS`.

## Control Flow

The runner builds rustc command lines with `-Zcodegen-backend`, sysroot, mini_core, libc link args, target/linker overrides, sanitizer flags in debug, and opt/LTO flags in release. It extracts expected test metadata from leading comments, then either runs the output locally or copies it into a qemu m68k chroot.

## Dependencies

It depends on `lang_tester`, `tempfile`, rustc, the built GCC backend shared library, build-sysroot output, `mini_core`, libc/ubsan for native debug runs, and qemu/sudo/chroot for cross-target execution.

## Integration Points

It integrates all requested compile/run test fixtures into the backend CI workflow and encodes target-specific ignore lists such as m68k exclusions.

## Risks

Risks include hard-coded paths, target filtering drift, false positives if copy/runtime commands fail in ways not surfaced, and duplicated logic with `lang_tests_common.rs`.

## Test and Build Signals

Signals are the printed test groups `lang compile`, `[DEBUG] lang run`, and `[RELEASE] lang run`, plus per-file compiler/runtime statuses extracted from fixture comments.
