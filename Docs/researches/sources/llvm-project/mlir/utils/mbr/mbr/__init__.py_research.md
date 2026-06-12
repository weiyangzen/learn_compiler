# Research: sources/llvm-project/mlir/utils/mbr/mbr/__init__.py

## Purpose
This module defines the public Python API surface for the MBR benchmark runner package.

## Important APIs/Data Structures
`BenchmarkRunConfig` is a dataclass with a required `runner` callable and optional `compiler` callable. Its docstring describes the expected benchmark return contract.

## Control Flow
There is no runtime control flow beyond class definition. Importing the module defines the dataclass.

## Dependencies
Uses Python standard `dataclasses` and `typing`.

## Integration Points
Benchmark authors can import `BenchmarkRunConfig`, although `main.py` currently expects benchmark functions to return a two-tuple `(compiler, runner)` rather than this dataclass.

## Risks
The public dataclass and CLI implementation are not aligned, which may confuse users writing benchmark functions from the docstring alone.

## Test/Build Signals
Import tests should confirm `mbr.BenchmarkRunConfig` is available. Behavioral tests should clarify whether dataclass returns are intentionally unsupported by `mbr.main`.
