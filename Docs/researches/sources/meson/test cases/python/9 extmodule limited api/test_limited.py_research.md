# Research: sources/meson/test cases/python/9 extmodule limited api/test_limited.py

## Purpose
This Python file belongs to the `9 extmodule limited api` fixture in the `python` Meson test family. It is a helper script consumed by Meson custom targets, install scripts, or tests.

## Important APIs/Data Structures
Functions are `test_hello`; classes are none; imports are `limited`; notable calls are `test_hello`, `hello`. Important data structures are command-line arguments, file paths, environment variables, and small lists/dictionaries passed between Meson and the script.

## Control Flow
The visible control-flow elements are assertions. When Meson invokes the script, command-line arguments and the current build/install directory determine the concrete path through the file.

## Dependencies
This script depends on `limited`. It may also depend on generated files, source files, environment variables, or target outputs named by the neighboring Meson build definition.

## Integration Points
Integration points are Meson `find_program`, `run_command`, `custom_target`, `install_script`, or `test` calls that execute this script. Its stdout/stderr, created files, and process return code become observable build-system behavior.

## Risks
Script risks include platform-specific path handling, executable-bit or shebang interpretation, environment leakage, and accidental mismatch between Meson's declared outputs and the files the script actually writes.

## Test/Build Signals
The relevant signal is successful execution under the Meson step that owns the script. For install or custom-target scripts, expected output files must appear in the build or install tree; for tests, the process status and output must match fixture expectations.
