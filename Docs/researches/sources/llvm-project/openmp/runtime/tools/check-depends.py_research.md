# Research: sources/llvm-project/openmp/runtime/tools/check-depends.py

## Purpose

check binary/library dynamic dependencies against an optional expected dependency allowlist.

## Important APIs and Data Structures

`get_deps_readelf()`, `get_deps_otool()`, `get_deps_link()`, argparse options `--bare` and `--expected`, and shared helpers from `libomputils.py`. Declared functions/classes/tests include `get_deps_readelf`, `get_deps_otool`, `get_deps_link`, `main`.

## Control Flow

The script chooses a platform-specific dependency tool, parses dependency names, sorts them, optionally prints a bare list, and errors if any dependency is outside `--expected`.

## Dependencies

Python modules: `argparse`, `os`, `platform`, `re`, `sys`, `libomputils`.

## Integration Points

This script is used by OpenMP runtime build/test automation and shares helper behavior with sibling runtime tools.

## Risks

Parsing depends on external tool output formats and platform conventions. Error paths intentionally raise `ScriptError` so callers see nonzero exits rather than silently accepting bad artifacts.

## Test and Build Signals

Build signal is successful compilation of this source in its parent test/build context.
