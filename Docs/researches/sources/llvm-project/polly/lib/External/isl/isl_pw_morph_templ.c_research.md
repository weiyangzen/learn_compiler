# Research: sources/llvm-project/polly/lib/External/isl/isl_pw_morph_templ.c

## Purpose
Applies an `isl_morph` to the domain of a piecewise object.

## Important APIs and Data Structures
Generates `PW_morph_domain`, using `isl_morph`, `isl_set_preimage`, piecewise copy-on-write, and space restoration helpers.

## Control Flow
The function updates the overall domain space according to the morph and maps each piece domain through the morph while preserving the associated base expression.

## Dependencies
Depends on morph and set APIs available to the includer plus generated piecewise helpers. Local file signals: 52 lines; includes none declared directly; defines none declared directly.

## Integration Points
Used by simplification and coordinate-change paths that transform piecewise domains through affine morphisms.

## Risks
The morph domain/range must match the piecewise domain space. Mismatches or partial updates can leave inconsistent piece spaces.

## Test and Build Signals
Tests should morph empty and multi-piece objects and compare resulting domains against expected preimages.
