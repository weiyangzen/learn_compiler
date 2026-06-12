# Research: sources/rust/src/tools/run-make-support/src/external_deps/python.rs

## Purpose
This module returns the Python command configured for run-make tests.

## Important APIs/Data Structures
`python_command() -> Command` reads the `PYTHON` environment variable and wraps it in `Command`.

## Control Flow
The function performs a single environment lookup and command construction; callers add script paths and args.

## Dependencies
It depends on `Command` and `env_var`.

## Integration Points
Tests that need Python helpers use this function to honor compiletest's selected interpreter.

## Risks
It does not validate Python version compatibility; callers must document and enforce any version-specific needs.

## Test/Build Signals
Downstream Python-using tests passing indicates the configured interpreter works.
