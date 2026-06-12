# Research: sources/llvm-project/mlir/include/mlir/Tools/mlir-opt/MlirOptMain.h

## Purpose

`MlirOptMain.h` declares reusable APIs behind the `mlir-opt` optimizer driver, including option registration/parsing, configuration, core processing, and main-return conversion.

## Important APIs and Data Structures

- `VerbosityLevel`, `RemarkFormat`, and `RemarkPolicy` model diagnostic/remark output.
- `MlirOptMainConfig` is a fluent configuration object for dialect allowance, debug config, pass pipeline setup, bytecode emission, IRDL loading, pass listing, reproducers, dialect display, input splitting, explicit module parsing, diagnostic verification, verifier behavior, roundtrip verification, and remark filters.
- `PassPipelineFn` represents a pass-manager setup callback.
- CLI helpers: `registerCLIOptions`, `parseCLIOptions`, and `registerAndParseCLIOptions`.
- Processing entry points: `MlirOptMain(outputStream, buffer, registry, config)` and argument-based overloads.
- `asMainReturnCode` maps `LogicalResult` to `EXIT_SUCCESS`/`EXIT_FAILURE`.

## Control Flow

Tool binaries register CLI options against a dialect registry, parse command-line arguments, create a config, parse input IR, configure a pass manager through callback or parser, run requested passes/verifiers/reproducers, and emit text or bytecode output. The core overload accepts an already loaded memory buffer for embedders.

## Dependencies

The header depends on debug command-line setup, tool utilities, LLVM strings/streams/memory buffers, standard functional/memory/cstdlib, and MLIR pass/dialect registry declarations.

## Integration Points

It is the central entry point for `mlir-opt` and custom optimizer-like tools. It interacts with pass registration, dialect registration, parser configuration, bytecode writer options, diagnostics, split-input testing, reproducers, and remark infrastructure.

## Risks

Global LLVM command-line option registration can conflict if called multiple times in one process. Config defaults are part of tool behavior, especially verifier, explicit module, and diagnostic note settings. Pipeline callbacks must leave the pass manager valid, and bytecode flags must be kept in sync with writer support.

## Test and Build Signals

Signals include `mlir-opt` CLI tests, split-file tests, verifier and expected-diagnostic tests, bytecode emission tests, pass-pipeline parsing tests, reproducer tests, remark-output tests, and custom driver builds using the reusable APIs.
