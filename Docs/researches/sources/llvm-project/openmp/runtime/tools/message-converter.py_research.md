# Research: sources/llvm-project/openmp/runtime/tools/message-converter.py

## Purpose

convert OpenMP runtime message catalog data into generated enum, signature, default-message, and message catalog files.

## Important APIs and Data Structures

`TargetPlatform`, `Message`, `MessageData`, `parse_error()`, and generators for enum/signature/default/unix/windows message outputs. Declared functions/classes/tests include `TargetPlatform`, `set_system_override`, `system`, `ParseMessageDataError`, `__init__`, `parse_error`, `display_language_id`, `Message`, `__init__`, `toSrc`, `toMC`, `MessageData`, `__init__`, `getMeta`, `create`, `insert_header`.

## Control Flow

The script parses sectioned i18n input, preserves metadata and message text, platform-converts printf placeholders, then emits requested generated files according to command-line options.

## Dependencies

Python modules: `argparse`, `os`, `platform`, `re`, `sys`, `libomputils`.

## Integration Points

This script is used by OpenMP runtime build/test automation and shares helper behavior with sibling runtime tools.

## Risks

Parsing depends on external tool output formats and platform conventions. Error paths intentionally raise `ScriptError` so callers see nonzero exits rather than silently accepting bad artifacts.

## Test and Build Signals

Build signal is successful compilation of this source in its parent test/build context.
