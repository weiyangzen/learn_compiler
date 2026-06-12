# Research: sources/valgrind/coregrind/pub_core_sbprofile.h

## Purpose
Declares superblock profile reporting for translated execution blocks.

## Important APIs/Data Structures
Exports `VG_(get_and_show_SB_profile)(ULong ecs_done)`.

## Control Flow
When profiling is requested, callers collect and print counters. A zero `ecs_done` marks run-end profiling; nonzero calls report interval work and reset counters for the next interval.

## Dependencies
Includes `pub_core_basics.h`.

## Integration Points
Controlled by profiling options in `pub_core_options.h` and used by translation/scheduler code that tracks superblock execution.

## Risks
Counter reset semantics matter for interval reporting. Output interpretation depends on profiling flags selected elsewhere.

## Test/Build Signals
Profiling tests should execute translated blocks, request interval and final reports, and verify counters reset between interval dumps.
