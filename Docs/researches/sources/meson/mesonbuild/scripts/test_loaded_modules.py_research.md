# Research: sources/meson/mesonbuild/scripts/test_loaded_modules.py

## Purpose
Test helper that runs `meson_exe` and prints the list of loaded Python modules as JSON, used to monitor wrapper import overhead.

## Important APIs/Data Structures
`run(args) -> int` delegates to `meson_exe.run(args)` and then serializes `sys.modules.keys()`.

## Control Flow
The script executes the wrapped command first, ignores its return value, prints loaded module names, and returns `0`.

## Dependencies
Imports standard `sys` and `json`, plus sibling `meson_exe`.

## Integration Points
Used by Meson's unit tests, specifically to verify that executing wrapped commands does not load too much of Meson.

## Risks
Because it ignores the wrapped command return code, it is only suitable for import-count tests, not normal command execution. Loaded modules can vary by Python version and platform.

## Test/Build Signals
The expected signal is parseable JSON containing module names after a wrapper run. Tests should compare against an allowed module set or maximum count rather than exact ordering.
