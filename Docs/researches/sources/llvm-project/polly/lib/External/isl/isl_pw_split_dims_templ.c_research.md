# Research: sources/llvm-project/polly/lib/External/isl/isl_pw_split_dims_templ.c

## Purpose
Splits a block of dimensions in the piecewise object into separate tuple structure.

## Important APIs and Data Structures
Generates `PW_split_dims`, using dimension type, position, count, and generated space/domain update helpers.

## Control Flow
The object is copy-on-written, its global space is split, and every piece domain/base is updated to match the new dimension organization.

## Dependencies
Includes `isl_pw_macro.h` and relies on set/space split-dimension APIs available in the instantiation context. Local file signals: 38 lines; includes `isl_pw_macro.h`; defines none declared directly.

## Integration Points
Supports transformations that introduce nested domain/range tuple structure before binding or wrapping.

## Risks
Tuple metadata and positional interpretation must stay aligned across the global space and all piece domains.

## Test and Build Signals
Tests should split domain dimensions at different positions and ensure printed/read-back spaces match expectations.
