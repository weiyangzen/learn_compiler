# Research: sources/llvm-project/openmp/runtime/tools/libomputils.py

## Purpose

provide shared error reporting and command execution utilities for OpenMP runtime scripts.

## Important APIs and Data Structures

`ScriptError`, `RunResult`, `error()`, `print_*_line()`, and `execute_command()` wrapping `subprocess.Popen`. Declared functions/classes/tests include `ScriptError`, `__init__`, `error`, `print_line`, `print_info_line`, `print_error_line`, `RunResult`, `__init__`, `execute_command`.

## Control Flow

Callers run external tools through `execute_command()`, inspect captured stdout/stderr/return code, and raise `ScriptError` through `error()` for uniform failures.

## Dependencies

Python modules: `os`, `subprocess`, `sys`.

## Integration Points

This script is used by OpenMP runtime build/test automation and shares helper behavior with sibling runtime tools.

## Risks

Parsing depends on external tool output formats and platform conventions. Error paths intentionally raise `ScriptError` so callers see nonzero exits rather than silently accepting bad artifacts.

## Test and Build Signals

Build signal is successful compilation of this source in its parent test/build context.
