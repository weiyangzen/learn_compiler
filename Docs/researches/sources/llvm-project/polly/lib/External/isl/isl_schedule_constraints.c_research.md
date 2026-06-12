# Research: sources/llvm-project/polly/lib/External/isl/isl_schedule_constraints.c

## Purpose
Implements schedule-constraint objects used to describe scheduling problems: domain, context, validity, coincidence, proximity, and conditional-validity relations, plus transformation, printing, reading, and size queries.

## Important APIs and Data Structures
Exports copy/alloc/init/on-domain setters, getters for each constraint relation, add/apply transformation helpers, printer support, stream/file/string readers through template instantiation, parameter alignment, and counts of maps/basic maps. The object stores an array of `isl_union_map *constraint[isl_edge_last]`, an `isl_union_set *domain`, and an `isl_set *context`.

## Control Flow
Construction initializes empty maps over the domain. Setters replace individual relations after compatibility checks. `apply` transforms domains and relations through factor-domain/range helpers. Printing emits YAML fields for non-empty constraints; reading parses keyed YAML-like input and reconstructs the object. Count helpers traverse union maps and maps.

## Dependencies
Includes schedule-constraint, schedule, space, set/map/union headers, stream/printer templates, YAML print/read templates, and read-from-string template instantiation. Local file signals: 763 lines; includes `isl_schedule_constraints.h`, `isl/schedule.h`, `isl/space.h`, `isl/set.h`, `isl/map.h`, `isl/union_set.h`, `isl/union_map.h`, `isl/stream.h`; defines `BASE`, `KEY`, `KEY_ERROR`, `KEY_END`, `KEY_STR`, `KEY_EXTRACT`, `KEY_GET`, `TYPE_BASE`.

## Integration Points
Feeds ISL's scheduler with dependence and proximity information and provides serialization for external tools.

## Risks
Constraint relation domains/ranges must stay compatible with the schedule domain. Missing keys, tagged conditional-validity maps, and parameter alignment are high-risk parse/transform cases.

## Test and Build Signals
Tests should read and print constraints, set each relation, apply transformations, align parameters, and count maps/basic maps across empty and non-empty constraints.
