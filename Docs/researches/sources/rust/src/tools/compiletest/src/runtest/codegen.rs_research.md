# Research: sources/rust/src/tools/compiletest/src/runtest/codegen.rs

## Purpose
This module implements LLVM IR codegen tests. It compiles the test source to `.ll` and verifies the IR with FileCheck unless the test opts out.

## Important APIs/Data Structures
- `TestCx::run_codegen_test` is the only method in the file.
- It reuses `compile_test_and_save_ir` and `verify_with_filecheck` from `runtest.rs`.
- `skip_filecheck` in `TestProps` controls whether FileCheck runs after compilation.

## Control Flow
The runner requires `--llvm-filecheck`, compiles the test to LLVM IR, fails immediately if rustc exits unsuccessfully, and then verifies the generated `.ll` file with FileCheck unless skipped.

## Dependencies
The module depends only on `super::TestCx`; all command construction, output capture, and FileCheck invocation are centralized in `runtest.rs`.

## Integration Points
It is dispatched by `TestMode::Codegen`. Central compile-argument logic adds mode-specific codegen flags such as disabled debug assertions and source-order preservation.

## Risks
- It assumes `compile_test_and_save_ir` writes the expected output path and that FileCheck is configured.
- IR output can be sensitive to codegen backend changes, optimization defaults, and target flags.
- If a test sets `skip-filecheck`, compile success is the only signal.

## Test/Build Signals
A passing codegen test has a successful rustc invocation and, normally, a successful FileCheck process. Failing FileCheck output is wrapped in `fatal_proc_rec` for command/status/stdout/stderr visibility.
