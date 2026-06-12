# Research: sources/llvm-project/polly/lib/External/isl/include/isl/schedule_type.h

## Purpose
`schedule_type.h` defines schedule node kind constants and forward-declares schedule object types. It is the lightweight type header for schedule APIs.

## Important APIs/Data Structures
`enum isl_schedule_node_type` includes error, band, context, domain, expansion, extension, filter, leaf, guard, mark, sequence, and set node kinds. It forward-declares exported opaque `isl_schedule_node` and `isl_schedule`.

## Control Flow
There is no runtime flow. Other APIs use the enum to branch on node-specific behavior.

## Dependencies
The header has no includes beyond C++ linkage guards and relies on isl export annotations being available through the broader include environment.

## Integration Points
`schedule.h` and `schedule_node.h` include this file. AST and schedule traversal code use the enum to select valid operations for a node.

## Risks
Switch statements over node type should handle `isl_schedule_node_error` and future enum additions. Type-only inclusion does not provide constructors or accessors.

## Test/Build Signals
Compile tests should include this header alone and with full schedule headers. Runtime tests should indirectly verify enum values through node-type queries.
