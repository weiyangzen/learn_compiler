# Research: sources/llvm-project/third-party/benchmark/cmake/split_list.cmake

## Purpose

`split_list.cmake` defines a tiny helper to convert a CMake semicolon list into a space-separated string.

## Important APIs and Data Structures

The single API is `split_list(listname)`, which rewrites the named variable in the current scope.

## Control Flow

The macro calls `string(REPLACE ";" " " ${listname} "${${listname}}")`.

## Dependencies

It depends only on CMake macro and string semantics.

## Integration Points

It can be included by benchmark CMake code that needs to pass list-like variables to command lines or generated files as space-separated text.

## Risks

Because it mutates the variable in place and is a macro, scope and quoting behavior matter. Values containing literal semicolons cannot be preserved.

## Test and Build Signals

Signals include downstream command lines receiving expected space-separated values without broken quoting.
