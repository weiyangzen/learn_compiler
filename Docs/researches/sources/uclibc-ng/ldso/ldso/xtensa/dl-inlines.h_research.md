# Research: sources/uclibc-ng/ldso/ldso/xtensa/dl-inlines.h

## Purpose
Delegates Xtensa inline dynamic-loader helpers to the shared FDPIC inline header. This keeps Xtensa FDPIC support aligned with the common FDPIC implementation.

## Important APIs/Data Structures
This file declares no local API; it includes `../fdpic/dl-inlines.h`, making that header's inline helpers visible to Xtensa builds.

## Control Flow
There is no runtime control flow in this file. Its effect is purely preprocessor inclusion.

## Dependencies
Depends on the FDPIC inline header being available and compatible with Xtensa's load-address abstractions.

## Integration Points
Used by Xtensa ldso builds that need common FDPIC inline behavior. It complements `xtensa/dl-sysdep.h`, which also includes FDPIC support conditionally.

## Risks
Because this file is only an include bridge, semantic changes arrive indirectly from the shared FDPIC header. Xtensa-specific assumptions must be checked when that shared header changes.

## Test/Build Signals
Xtensa FDPIC builds are the main signal. Non-FDPIC builds should also confirm that this include path does not introduce incompatible declarations.
