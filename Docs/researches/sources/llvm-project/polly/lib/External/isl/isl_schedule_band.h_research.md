# Research: sources/llvm-project/polly/lib/External/isl/isl_schedule_band.h

## Purpose
Defines the `isl_schedule_band` structure and declares its internal manipulation API.

## Important APIs and Data Structures
The struct stores `ref`, member count `n`, `coincident[]`, `permutable`, partial schedule `mupa`, `anchored`, AST build options, and loop-type arrays for normal and isolate paths. Declarations cover construction, lifecycle, equality, metadata access, AST options, arithmetic/tile transforms, drop, gist, reset-user, alignment, and pullback.

## Control Flow
No runtime flow; the header documents the state that implementation functions must keep synchronized.

## Dependencies
Includes `isl/aff.h`, `isl/ast_type.h`, and `isl/union_map.h`. Local file signals: 126 lines; includes `isl/aff.h`, `isl/ast_type.h`, `isl/union_map.h`; defines `ISL_SCHEDULE_BAND_H`.

## Integration Points
Shared by schedule-band implementation and schedule-tree/node code that owns band nodes.

## Risks
Array ownership and length invariants are central. Public-looking declarations are internal here, so callers must honor ownership annotations and anchored-option semantics.

## Test and Build Signals
Build success of schedule tree users and schedule-band transformation tests validate this contract.
