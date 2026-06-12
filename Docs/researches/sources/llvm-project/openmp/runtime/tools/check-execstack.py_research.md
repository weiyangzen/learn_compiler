# Research: sources/llvm-project/openmp/runtime/tools/check-execstack.py

## Purpose

verify a library does not request an executable stack.

## Important APIs and Data Structures

`is_stack_executable_readelf()`, `readelf -l -W`, regex parsing of the GNU_STACK/STACK program header, and `libomputils.error()`. Declared functions/classes/tests include `is_stack_executable_readelf`, `main`.

## Control Flow

The script extracts the single stack segment line, parses the flags field, and fails if the execute flag is present.

## Dependencies

Python modules: `argparse`, `os`, `re`, `sys`, `libomputils`.

## Integration Points

This script is used by OpenMP runtime build/test automation and shares helper behavior with sibling runtime tools.

## Risks

Parsing depends on external tool output formats and platform conventions. Error paths intentionally raise `ScriptError` so callers see nonzero exits rather than silently accepting bad artifacts.

## Test and Build Signals

Build signal is successful compilation of this source in its parent test/build context.
