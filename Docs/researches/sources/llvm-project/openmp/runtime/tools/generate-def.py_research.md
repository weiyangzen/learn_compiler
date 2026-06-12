# Research: sources/llvm-project/openmp/runtime/tools/generate-def.py

## Purpose

generate a Windows linker `.def` export file from libomp export metadata.

## Important APIs and Data Structures

`DllExports`, conditional `%ifdef/%ifndef/%endif` parsing, ordinal validation, uppercase alias generation, and `generate_def()`. Declared functions/classes/tests include `DllExports`, `__init__`, `add_uppercase_entries`, `create`, `err`, `generate_def`, `main`.

## Control Flow

The parser reads export entries, applies definitions, rejects duplicate/reserved ordinals, synthesizes uppercase `omp_`/`kmp_` aliases, and writes sorted `EXPORTS` entries.

## Dependencies

Python modules: `argparse`, `os`, `re`, `sys`, `libomputils`.

## Integration Points

This script is used by OpenMP runtime build/test automation and shares helper behavior with sibling runtime tools.

## Risks

Parsing depends on external tool output formats and platform conventions. Error paths intentionally raise `ScriptError` so callers see nonzero exits rather than silently accepting bad artifacts.

## Test and Build Signals

Build signal is successful compilation of this source in its parent test/build context.
