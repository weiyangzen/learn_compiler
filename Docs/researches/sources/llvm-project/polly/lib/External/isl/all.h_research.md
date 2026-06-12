# Research: sources/llvm-project/polly/lib/External/isl/all.h

## Purpose
`all.h` is a convenience aggregate header that includes a broad set of public isl APIs for tools that want one include for common isl objects and operations.

## Important APIs/data structures
It includes headers for identifiers, spaces, values, affine expressions, sets, maps, ILP, union sets/maps, flow, schedules, schedule nodes, AST building, and fixed boxes.

## Control flow
There is no runtime control flow; preprocessing expands the listed public headers.

## Dependencies
The header depends on the public isl include tree being available and ordered so the listed headers can include their own prerequisites.

## Integration points
`dep.c` includes this file as a minimal translation unit or dependency aggregation point. External tools may also use it to pull in common isl declarations.

## Risks
Aggregate headers can increase compile time and hide exact dependencies. If a public isl header is renamed or removed, this header breaks immediately.

## Test/build signals
A basic compile of any translation unit including `all.h`, such as `dep.c`, signals that the included public isl headers are available and mutually compatible.
