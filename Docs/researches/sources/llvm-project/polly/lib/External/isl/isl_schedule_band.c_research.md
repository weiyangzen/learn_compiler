# Research: sources/llvm-project/polly/lib/External/isl/isl_schedule_band.c

## Purpose
Implements schedule-band objects: partial schedules plus per-member coincidence, permutability, AST loop types, isolate options, tiling, point schedule construction, scaling, shifting, dropping, parameter alignment, pullback, and gist.

## Important APIs and Data Structures
Exports allocation from `isl_multi_union_pw_aff`, copy/cow/free, equality, member count/coincident setters, permutable setter, anchored query, space/partial-schedule access, AST build option get/set/replace, isolate option extraction, scale/scale-down/mod/tile/point/shift/drop, reset-user, align-params, pullback, and gist.

## Control Flow
Construction records the partial schedule dimension count and initializes per-member metadata. Mutators copy-on-write, update the partial schedule or option sets, and keep derived flags such as `anchored` synchronized. Tiling and point construction transform the multi-union-pw-aff schedule while adjusting metadata arrays.

## Dependencies
Includes string, value/space/map/schedule-node APIs, `isl_schedule_band.h`, and private schedule headers. Local file signals: 1311 lines; includes `string.h`, `isl/val.h`, `isl/space.h`, `isl/map.h`, `isl/schedule_node.h`, `isl_schedule_band.h`, `isl_schedule_private.h`; defines none declared directly.

## Integration Points
Schedule tree band nodes use this object to represent band-local scheduling and AST-generation metadata.

## Risks
Metadata arrays must remain the same length as the partial schedule. AST option parsing/replacement can silently drop isolate or loop-type semantics if tuple names are mishandled.

## Test and Build Signals
Tests should cover coincidence/permutable changes, AST option round-trips, tiling/point schedules, member drops, alignment, pullback, and equality.
