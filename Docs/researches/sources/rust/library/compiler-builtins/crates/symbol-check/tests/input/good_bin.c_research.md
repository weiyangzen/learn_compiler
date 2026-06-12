# Research: sources/rust/library/compiler-builtins/crates/symbol-check/tests/input/good_bin.c

## Purpose

This minimal C program is a positive executable fixture for symbol-check.

## Important APIs/Data Structures

The only API is `int main() {}`.

## Control Flow

The test suite compiles it into an executable and runs symbol-check with visibility disabled, expecting no duplicate, core, or executable-stack problems under normal linker settings.

## Dependencies

Dependencies are the target C compiler and executable-link support.

## Integration Points

It integrates with `test_good_bin` and also serves as an input when constructing an executable-stack negative case with linker flags.

## Risks

Target environments without executable support skip this fixture. Linker defaults can affect GNU stack metadata on ELF targets.

## Test/Build Signals

Expected signal is a successful symbol-check run for the normal binary and failure only when explicitly linked with `-z execstack`.
