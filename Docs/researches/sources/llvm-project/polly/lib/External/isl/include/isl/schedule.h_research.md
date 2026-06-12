# Research: sources/llvm-project/polly/lib/External/isl/include/isl/schedule.h

## Purpose
`schedule.h` declares APIs for building, constraining, computing, transforming, traversing, parsing, and printing isl schedules. Schedules model execution order trees over union-set domains.

## Important APIs/Data Structures
The central types are `isl_schedule_constraints` and `isl_schedule`. Option APIs configure schedule coefficient/constant limits, band-depth/coincidence maximization, splitting, SCC serialization, and related behavior. Constraint APIs construct constraints on a domain and set/get context, validity, coincidence, proximity, and conditional validity maps. Schedule APIs construct empty/domain schedules, compute schedules, get maps/domains/roots, traverse/map schedule nodes, insert context/partial schedules/guards, sequence or set schedules, restrict/gist domains, align params, pull back, expand, parse, print, dump, and stringify.

## Control Flow
A typical scheduling flow creates `isl_schedule_constraints` on a domain, sets dependence/proximity/context relations, computes an `isl_schedule`, then traverses or rewrites its `isl_schedule_node` tree. Schedule modifications consume schedules and return new schedules. Top-down traversal receives kept nodes; bottom-up mapping consumes and replaces nodes.

## Dependencies
It includes `union_set_type.h`, `union_map_type.h`, `schedule_type.h`, `aff_type.h`, `space_type.h`, `set_type.h`, `list.h`, and `printer_type.h`. It depends on union sets/maps, sets, spaces, multi union piecewise affine schedules, schedule nodes, and printers.

## Integration Points
`schedule_node.h` provides node-level tree manipulation. Union maps carry validity, proximity, and schedule maps. The options layer controls schedule generation. Printers and stream parsing support textual schedule representations.

## Risks
Computed schedules are sensitive to option values and correctness of dependence relations. Constraint domains and maps must be space-compatible. Tree rewrites can invalidate assumptions about anchoring or domain coverage. Conditional validity has two separate maps, making swapped arguments a realistic caller risk.

## Test/Build Signals
Tests should compute schedules from simple dependence graphs, verify option setters/getters, round-trip parse/print schedule constraints and schedules, traverse roots/domains/maps, and exercise insert/sequence/set/restrict/pullback/expand operations.
