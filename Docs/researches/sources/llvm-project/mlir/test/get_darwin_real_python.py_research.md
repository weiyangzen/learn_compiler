# Research: sources/llvm-project/mlir/test/get_darwin_real_python.py

## Purpose

Utility script that prints the real Python executable path on Darwin systems where the visible Python binary may be a shim.

## Important APIs and Data Structures

Uses Python `ctypes` to load `/usr/lib/system/libdyld.dylib` and call `_NSGetExecutablePath` into a string buffer.

## Control Flow

The script defines `getDarwinRealPythonExecutable`, asks dyld for the current executable path, decodes it as UTF-8, strips whitespace, and prints it.

## Dependencies

Depends on macOS dyld, Python `ctypes`, and a Darwin runtime; it is not portable to non-Darwin systems.

## Integration Points

Used by MLIR/LLVM test infrastructure when it needs the actual Python binary rather than `/usr/bin/python` or `xcrun` shim paths.

## Risks

Hard-coded Darwin library and fixed initial buffer size are platform assumptions. Running it off macOS will fail.

## Test and Build Signals

The direct signal is script output containing a concrete Python executable path on macOS.
