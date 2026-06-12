# Research: sources/llvm-project/polly/lib/External/isl/polyhedron_detect_equalities.c

## Purpose
Implements equality detection for polyhedra by finding implicit bidirectional constraints and normalizing them into explicit equalities.

## Important APIs/Data Structures
- Visible entry points/functions/classes: `main`
- Visible data structures/types: `isl_basic_set`, `isl_ctx`

## Control Flow
- Runtime behavior is organized around 1 visible function definitions. Local flow uses 0 `for` loops, 0 `while` loops, and 0 `if` tokens, indicating the main paths are validation/error checks around iterative constraint, schedule, printing, or pass-management operations.

## Dependencies
- Direct includes: `isl/set.h`

## Integration Points
- Integrated into Polly through the vendored isl library. Public-facing behavior reaches Polly through isl APIs, while many files here are private implementation or generator templates.

## Risks
- Arithmetic is over exact integer/rational polyhedral state; sign, normalization, and emptiness mistakes can silently produce wrong geometry.

## Test/Build Signals
- Build signal is successful compilation of vendored isl within Polly; behavioral signal comes from isl/Polly tests that exercise the affected geometry, printing, schedule, or conversion path.

## Local Notes
- Source footprint: 30 lines in `polyhedron_detect_equalities.c`.
- Local comment signal: * Copyright 2008-2009 Katholieke Universiteit Leuven * * Use of this software is governed by the MIT license * * Written by Sven Verdoolaege, K.U.Leuven, Depart
