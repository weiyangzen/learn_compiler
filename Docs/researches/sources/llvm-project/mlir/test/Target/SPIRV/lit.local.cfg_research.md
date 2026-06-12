# Research: sources/llvm-project/mlir/test/Target/SPIRV/lit.local.cfg

## Purpose

Local lit configuration for the SPIR-V target tests.

## Important APIs and Data Structures

Uses lit `config` feature/availability settings in a local Python config file.

## Control Flow

When lit descends into this directory, it imports this local config and applies its settings to tests below the SPIR-V target subtree.

## Dependencies

Depends on lit configuration objects supplied by the parent MLIR test suite.

## Integration Points

Scopes SPIR-V target test behavior without changing unrelated target tests.

## Risks

A local config can accidentally hide or enable tests for the whole subtree; keeping it minimal reduces surprise.

## Test and Build Signals

Validated indirectly by lit discovery and execution of `mlir/test/Target/SPIRV` tests.
