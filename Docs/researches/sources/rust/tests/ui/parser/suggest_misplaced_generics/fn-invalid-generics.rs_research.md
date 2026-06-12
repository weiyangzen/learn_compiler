# Research: sources/rust/tests/ui/parser/suggest_misplaced_generics/fn-invalid-generics.rs

## Purpose
This parser test ensures no misleading misplaced-generics suggestion is emitted when the generic parameter list itself is invalid. It is part of the issue 103366 coverage.

## Important APIs/Data Structures
The file contains malformed `fn<~>()> id(x: T) -> T { x }`. The important tokens are the misplaced `<` and invalid `~>()>` sequence, which prevents reliable generic parsing.

## Control Flow
The parser reads `fn`, expects an identifier, and finds `<`. Because the following tokens do not form a valid generic parameter list, it should report only the primary parser error and avoid help suggesting a move.

## Dependencies
The file is self-contained. It depends on robust parser recovery when generic-list parsing fails.

## Integration Points
The UI annotation checks the `expected identifier, found '<'` error. The source comments define the integration requirement: diagnostics must suppress suggestions when generics cannot be parsed.

## Risks
Overeager suggestion logic could generate a rustfix for nonsensical syntax, making diagnostics worse or producing invalid edits. Recovery may also cascade into unrelated errors if the invalid tokens are not contained.

## Test/Build Signals
The expected build fails at `<` without the misplaced-generics help seen in valid generic-list cases. Absence of the suggestion is the key signal.
