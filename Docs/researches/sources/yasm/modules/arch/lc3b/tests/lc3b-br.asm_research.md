# Research: sources/yasm/modules/arch/lc3b/tests/lc3b-br.asm

## Purpose
LC-3b branch-condition encoding fixture.

## Important APIs/Data Structures
Uses all condition combinations: `br`, `brn`, `brz`, `brp`, `brnz`, `brnp`, `brzp`, and `brnzp` targeting a final `label`.

## Control Flow
Assembler parses each mnemonic variant, sets condition bits, computes PC-relative displacement to the shared label, and emits fixed 2-byte branch instructions.

## Dependencies
Depends on LC-3b mnemonic recognition, condition-bit encoding, and 9-bit PC-relative value output.

## Integration Points
Integrates generated identifier/parser logic with branch bytecode and span checking.

## Risks
Risk is alias equivalence between `br` and `brnzp` or swapped condition bits.

## Test/Build Signals
Signal is expected `.hex` output for all branch forms.
