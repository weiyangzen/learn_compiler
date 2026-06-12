# Research: sources/rustfmt/tests/source/visual-fn-type.rs

## Purpose

This fixture tests visual indentation for long function pointer type aliases.

## Important APIs and Data Structures

Important configuration sets `rustfmt-indent_style: Visual`. The core syntax is `type ... = unsafe extern "C" fn(...)` with multiple pointer arguments and one trailing semicolon split onto its own line.

## Control Flow

Rustfmt formats type aliases, aligns function arguments visually under the opening parenthesis, and positions the return semicolon consistently.

## Dependencies

It depends on type alias formatting, function pointer type formatting, unsafe extern ABI syntax, and visual indentation configuration.

## Integration Points

The file integrates with rustfmt indentation-style regression tests for type-level function signatures.

## Risks

Risks include drift between visual and block indentation modes, incorrect ABI/unsafe placement, and poor semicolon placement after multiline function pointer types.

## Test and Build Signals

Signals are fixture diffs when running rustfmt tests with visual indentation settings.
