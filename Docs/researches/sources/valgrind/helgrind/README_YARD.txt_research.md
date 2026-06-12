# Research: sources/valgrind/helgrind/README_YARD.txt

## Purpose
Short design overview for YARD, "Yet Another Race Detector", built on the Helgrind framework.

## Important APIs/Data Structures
Describes shadowing each memory location with two vector timestamps: earliest safe read point and earliest safe write point. It also identifies `libhb_core.c` and `libhb.h` as the standalone race-detection engine boundary.

## Control Flow
The document summarizes the approach, then lists implementation properties: modularity, scalable storage management, dual-stack race reporting, pure happens-before operation, normal Helgrind invocation, and lock-order disabling with `--track-lockorders=no`.

## Dependencies
Depends conceptually on vector timestamps, happens-before race detection, Helgrind's tool framework, and libhb's standalone API.

## Integration Points
Provides high-level rationale for Helgrind's split between frontend/intercepts/error reporting and the lower-level happens-before engine.

## Risks
The file references an old SVN branch and may not fully describe the current implementation. It is architectural context rather than a maintained user manual.

## Test/Build Signals
No direct build signal. Relevant behavioral signals are Helgrind tests that demonstrate scalable race detection and reporting of conflicting call stacks.
