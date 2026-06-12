# Research: sources/rust/src/tools/run-make-support/src/external_deps/clang.rs

## Purpose
This module wraps Clang invocations for run-make tests that need Clang-specific compilation or preprocessing.

## Important APIs/Data Structures
It exposes `clang() -> Clang` and a `Clang` builder embedding `Command`. Builder methods add inputs, output paths, language/compile/link flags, and common macro-provided execution helpers.

## Control Flow
Construction reads the configured Clang path from environment, creates a command, and subsequent builder methods append flags before `run` or `run_fail`.

## Dependencies
It depends on `Command`, environment helpers, path APIs, and the common-helper macro.

## Integration Points
Tests use it when LLVM/Clang behavior is relevant, especially codegen, linking, or object-format scenarios.

## Risks
Requires a valid Clang in the test environment. Its methods encode a subset of Clang flags; unsupported cases require generic `arg`.

## Test/Build Signals
Successful Clang command execution and produced artifacts are the primary signals; failures panic with command output.
