# Research: sources/ninja/src/util_test.cc

## Purpose
This file tests selected utility functions from `util.cc`, with emphasis on path canonicalization, Windows slash-bit tracking, shell/Win32 escaping, and ANSI escape stripping.

## Important APIs/data structures
Tests call `CanonicalizePath`, `GetShellEscapedString`, `GetWin32EscapedString`, and `StripAnsiEscapeCodes`. A local helper wraps `CanonicalizePath(std::string*)` while ignoring slash bits. GoogleTest assertions define expected normalized paths and escaped strings.

## Control flow
The path tests mutate a string repeatedly and compare against expected canonical forms. Windows-only sections also verify `slash_bits` values for normalized backslashes and high component counts. `NotNullTerminated` passes an explicit buffer length to verify canonicalization does not scan past the intended segment. Escaping tests compare exact escaped output for complex and safe strings. ANSI tests verify incomplete escape handling and stripping of clang-style color sequences.

## Dependencies
The file depends on `util.h`, `test.h`, GoogleTest, and standard library functions such as `std::count` and `strncmp` through included headers.

## Integration points
These tests protect behavior relied on by manifest parsing, path identity, command construction, and diagnostic display. Windows slash tracking is relevant to depfile and path normalization behavior elsewhere in Ninja.

## Risks
Expected strings encode nuanced path semantics, including preserving leading `..`, preserving absolute root behavior, and reducing `foo/..` to `.`. Any platform-specific path change can break many tests. The ANSI stripper tests cover only CSI-style sequences and do not guarantee full terminal-control parsing.

## Test/build signals
Passing this file gives strong signal for path normalization compatibility. Windows builds exercise additional slash tracking cases, while POSIX builds exercise long component paths without backslash conversion.
