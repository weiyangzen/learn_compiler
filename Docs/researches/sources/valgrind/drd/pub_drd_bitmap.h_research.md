# Research: sources/valgrind/drd/pub_drd_bitmap.h

## Purpose
Defines the public DRD bitmap interface used to record per-segment memory loads/stores, query address ranges, merge access sets, and detect/report conflicting accesses between thread segments.

## Important APIs/Data Structures
types/classes: `typedef enum`, `bitmap`, `bm_cache_elem`, `bitmap2`; macros/constants: `__PUB_DRD_BITMAP_H`, `LHS_R`, `LHS_W`, `RHS_R`, `RHS_W`, `HAS_RACE`, `DRD_BITMAP_N_CACHE_ELEM`; state variables: `DRD_`.

## Control Flow
This header is declarative: including code uses its types/macros and calls implementation functions elsewhere; no local runtime control path is defined here.

## Dependencies
includes `"drd_basics.h"`, `"pub_tool_basics.h"`, `"pub_tool_oset.h"`; uses DRD annotations/client requests.

## Integration Points
Integrated by DRD core implementation files that need memory-access bitmaps, race conflict checks, and diagnostic race reporting. It depends on Valgrind public tool types and DRD naming macros.

## Risks
client annotations must remain paired and correctly scoped or they can hide real races or create false positives.

## Test/Build Signals
No direct `Makefile.am` entry was found in the listed subset; treat as helper or manually invoked asset.
