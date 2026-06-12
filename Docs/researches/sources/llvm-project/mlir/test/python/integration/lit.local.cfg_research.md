# Research: sources/llvm-project/mlir/test/python/integration/lit.local.cfg

## Purpose

`lit.local.cfg` gates the Python integration test directory on the lit configuration flag `mlir_include_integration_tests`.

## Important APIs/Data Structures

The only data structure is the lit `config` object. The file reads `config.mlir_include_integration_tests` and assigns `config.unsupported = True` when integration tests are disabled.

## Control Flow

At lit configuration load time, the file checks the flag. If false, the entire local directory is marked unsupported and tests below it are skipped.

## Dependencies

It depends on lit's injected `config` object and no project Python imports.

## Integration Points

The file integrates this test subtree with the larger MLIR lit configuration, allowing build bots to opt integration tests in or out.

## Risks

A typo in the config flag or unsupported assignment would cause unintended execution or skipping of integration tests. There is no standalone unit test for this config snippet.

## Test/Build Signals

The build signal is lit discovery behavior: integration tests in this directory are unsupported unless `mlir_include_integration_tests` is enabled.
