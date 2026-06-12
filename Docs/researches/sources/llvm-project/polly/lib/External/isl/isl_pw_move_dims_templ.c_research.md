# Research: sources/llvm-project/polly/lib/External/isl/isl_pw_move_dims_templ.c

## Purpose
Moves dimensions between positions and dimension types in a piecewise object.

## Important APIs and Data Structures
Generates `PW_move_dims`, operating on `isl_dim_type`, source/destination offsets, global space, piece domains, and base expressions.

## Control Flow
The function copy-on-writes the object, updates the global space, and applies the same dimension move to all piece domains and relevant element data.

## Dependencies
Uses generated piecewise helpers and ISL set/space dimension-moving APIs from the including context. Local file signals: 53 lines; includes none declared directly; defines none declared directly.

## Integration Points
Supports API calls that reorganize parameters, domain dimensions, or range dimensions before alignment and composition.

## Risks
Moving dimensions between type categories is prone to off-by-one errors because positions are interpreted in different coordinate spaces.

## Test and Build Signals
Tests should move zero, one, and multiple dimensions across parameter/domain/range categories and verify names and ids are preserved.
