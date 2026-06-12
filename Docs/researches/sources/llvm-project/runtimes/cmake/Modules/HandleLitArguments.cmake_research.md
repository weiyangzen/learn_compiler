# Research: sources/llvm-project/runtimes/cmake/Modules/HandleLitArguments.cmake

## Purpose

`HandleLitArguments.cmake` serializes CMake variables into Python assignments for lit test configuration files.

## Important APIs and Data Structures

It defines `serialize_lit_param(output_var param value)`, `serialize_lit_string_param(output_var param value)`, and `serialize_lit_params_list(output_var list)`.

## Control Flow

The scalar macros append `config.<param> = <value>` or quoted string assignments into an output variable. The list macro parses entries of the form `name=value`, strips the leading equals sign from values, and serializes them as strings.

## Dependencies

It depends only on CMake string/list processing and lit's convention of Python `config` assignments.

## Integration Points

Runtime test configuration files can use these macros to transfer build-time paths, options, and feature settings into lit.

## Risks

The list parser assumes every item contains `=`, and only double quotes are escaped. Values needing richer Python escaping may require additional handling.

## Test and Build Signals

Signals include generated lit config fragments importing without Python syntax errors and lit tests seeing the expected `config` attributes.
