# Research: sources/yasm/libyasm/tests/value-err.asm

## Purpose
Negative tests for invalid symbolic value expressions in x86 operands and data.

## Important APIs/Data Structures
Uses `label`, memory operand `label/2+1`, multiplied symbol `label*2`, direct memory symbol with offset, `wrt`, and data expressions `label`, `label<<5`, `label>>2`.

## Control Flow
Assembler defines a label, then encounters expressions that should not be legal relocation/value forms because the symbol is divided, multiplied, shifted left, or otherwise unsplittable for the context.

## Dependencies
Depends on x86 operand parsing, `yasm_value_finalize`, WRT handling, relocation validation, and diagnostics.

## Integration Points
Integrates frontend expression syntax with the core value splitter and backend relocation constraints.

## Risks
Risk is accepting invalid relocations or producing misleading diagnostics when an expression contains a symbol in a non-additive context.

## Test/Build Signals
Expected signal is controlled assembler errors matching the fixture diagnostics.
