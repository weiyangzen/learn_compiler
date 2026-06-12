# Research: sources/llvm-project/polly/lib/External/isl/isl_schedule.c

## Purpose
Implements the top-level `isl_schedule` wrapper around schedule trees, including construction, reference management, traversal, transformation, domain extraction, insertion of schedule nodes, pairing, and printing.

## Important APIs and Data Structures
Exports constructors from schedule tree/domain, empty schedules, copy/cow/free, root and domain accessors, top-down and bottom-up traversal, reset-user, align-params, pullback, expand, intersect/gist domain, map extraction, partial-schedule/context/guard insertion, `isl_schedule_pair`, sequence/set builders, and `isl_printer_print_schedule`.

## Control Flow
Most mutators copy-on-write the schedule, operate on the root schedule tree through schedule-node helpers, and rebuild the wrapper. Pairing creates a filter structure for children of sequence or set nodes. Printing delegates to the schedule-tree printer through the generic printer template.

## Dependencies
Includes public schedule/map/set/node/printer headers plus private aff, schedule, tree, and node headers; includes print template for `BASE schedule`. Local file signals: 685 lines; includes `isl/ctx.h`, `isl/val.h`, `isl_aff_private.h`, `isl/map.h`, `isl/set.h`, `isl/schedule.h`, `isl/schedule_node.h`, `isl_sort.h`; defines `BASE`.

## Integration Points
Top-level API consumed by schedule construction, transformation, serialization, and downstream AST/code-generation paths.

## Risks
Schedule tree ownership is layered through wrapper, node, and tree objects; incorrect cow/free behavior can leak or mutate shared schedules. Domain consistency across insertions is critical.

## Test and Build Signals
Tests should construct schedules from domains, insert bands/context/guards, traverse and rewrite nodes, compare equality, print schedules, and extract union maps.
