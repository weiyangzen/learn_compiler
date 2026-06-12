# Research: sources/rust-clippy/tests/ui/zero_repeat_side_effects_unfixable.rs

## Purpose
Covers valid diagnostics where automated suggestions are unsafe because element types are unnameable or never type is unavailable.

## Important APIs/Data Structures
Primary lint: `clippy::zero_repeat_side_effects`. Uses closure literals and `[panic!(); 0]` without `never_type`.

## Control Flow
Both zero-repeat expressions trigger diagnostics with `//@no-rustfix`.

## Dependencies
Depends on type nameability and rustfix applicability.

## Integration Points
Complements fixable zero-repeat tests by guarding suggestion suppression.

## Risks
Suggesting a type annotation for unnameable types would produce uncompilable code.

## Test/Build Signals
UI run expects warnings but no fixes.
