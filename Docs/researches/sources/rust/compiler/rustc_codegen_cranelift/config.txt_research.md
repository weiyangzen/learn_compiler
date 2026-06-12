# Research: sources/rust/compiler/rustc_codegen_cranelift/config.txt

## Purpose

`config.txt` is the user-editable switch file for cg_clif's build system and test suite.

## Important APIs/Data Structures

Important keys are the commented `keep_sysroot` option and enabled test-suite entries such as `testsuite.no_sysroot`, `testsuite.base_sysroot`, `testsuite.extended_sysroot`, individual `build.*`, `jit.*`, `aot.*`, and external crate test names. Comments describe how to skip tests by commenting lines.

## Control Flow

`config::get_bool` reads this file, strips comments, treats bare keys as true, and treats missing/commented keys as false. The test runner checks both suite-level and individual test keys before running cases.

## Dependencies

Dependencies are `build_system/config.rs` and the exact key strings used in `tests.rs` and `build_sysroot.rs`.

## Integration Points

It integrates with `./y.sh test`, `--skip-test`, sysroot cache behavior, JIT/base/extended suite selection, and developer workflows that need faster partial validation.

## Risks

Risks include stale keys after tests are renamed, accidental value assignment to boolean keys, and silently skipping important coverage by commenting a line. The file is read from the process working directory.

## Test/Build Signals

Signals are tests being skipped or run according to comments, `keep_sysroot` preserving stdlib build artifacts when enabled, and `./y.sh test --skip-test <name>` combining correctly with this file.
