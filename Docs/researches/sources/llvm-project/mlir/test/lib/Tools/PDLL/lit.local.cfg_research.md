# Research: sources/llvm-project/mlir/test/lib/Tools/PDLL/lit.local.cfg

## Purpose
Adjusts lit discovery for the PDLL test library directory.

## Important APIs/Data Structures
Mutates `config.suffixes` by removing `.pdll`.

## Control Flow
When lit enters this directory it removes PDLL files from recognized test suffixes so support PDLL inputs are not executed directly here.

## Dependencies
Depends on inherited root lit configuration containing `.pdll` in suffixes.

## Integration Points
Prevents generated/source PDLL support files in `test/lib/Tools/PDLL` from being treated as lit tests.

## Risks
If root suffixes change, unconditional removal may raise an error or become unnecessary.

## Test/Build Signals
Lit discovery should not collect `.pdll` files from this support directory.

Source length: 1 lines.
