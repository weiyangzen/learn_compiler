# Research: sources/yasm/libyasm/tests/value-shr-symexpr.asm

## Purpose
Tests right-shift handling for symbolic expressions, including legal and illegal split forms.

## Important APIs/Data Structures
Uses `foo`, `(foo+((1<<9)-1))`, shifted `(foo+mask) >> 9`, label `foo`, and `(bar+foo)>>(0+1)` before label `bar`.

## Control Flow
Assembler emits word data for raw and adjusted symbols, then evaluates shift expressions where only certain single-symbol forms can be represented by the value splitter.

## Dependencies
Depends on expression simplification, top-level `SHR`, symbol extraction, label resolution, and word data output.

## Integration Points
Integrates with `yasm_value` right-shift tracking (`rshift`) and diagnostics for multiple-symbol shifted expressions.

## Risks
Risk is treating a complex shifted symbol expression as relocatable when only a single shifted symbol is supported.

## Test/Build Signals
Signal is expected success/error pattern for shifted value expressions.
