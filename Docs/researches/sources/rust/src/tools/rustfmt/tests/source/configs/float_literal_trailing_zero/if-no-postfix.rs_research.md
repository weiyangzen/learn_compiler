# Research: sources/rust/src/tools/rustfmt/tests/source/configs/float_literal_trailing_zero/if-no-postfix.rs

## Purpose
Configuration-specific rustfmt source fixture for `float_literal_trailing_zero=IfNoPostfix` behavior, preserving intentionally unformatted Rust syntax as the test input.

## Important APIs/Data Structures
Declared Rust items: `fn float_literals`, `fn range_bounds`, `fn method_calls`, `fn line_wrapping`. Rustfmt option markers: `float_literal_trailing_zero: IfNoPostfix`. Fixture metrics: 48 lines, 1 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
No production execution flow is intended. The file is parsed as a rustfmt fixture under float_literal_trailing_zero=IfNoPostfix; control-flow constructs inside it exist to exercise formatter decisions rather than application behavior.

## Dependencies
depends on the rustfmt config directive encoded in the file header or path.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `configs/float_literal_trailing_zero/if-no-postfix.rs`. The path and header configure a specific rustfmt option variant for the fixture runner.

## Risks
the source is intentionally shaped for one rustfmt option; normalizing it by hand can invalidate the fixture; comment placement and exact text are often the assertion surface; macro syntax may be deliberately unusual and should not be refactored casually.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `float_literal_trailing_zero: IfNoPostfix`.
