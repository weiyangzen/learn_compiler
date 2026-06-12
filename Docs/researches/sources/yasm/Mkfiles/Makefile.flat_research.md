# Research: sources/yasm/Mkfiles/Makefile.flat

## Purpose
This flat makefile provides another configure-free Yasm build path by explicitly listing generated files, module objects, helper tools, and final frontend binaries.

## Important APIs/Data Structures
Its important structures mirror the DJGPP makefile: object-list variables, generated-source targets, generator tool targets, pattern compilation rules, and final `yasm`/`ytasm`/`vsyasm` link targets.

## Control Flow
A flat dependency graph builds generator executables, uses them to generate macro/parser/version files, compiles all listed sources, and links the frontends.

## Dependencies
Depends on make, a C compiler, the repository source layout, and checked-in or generated configuration headers suitable for the target environment.

## Integration Points
Integrates with Yasm as a fallback/manual build mechanism outside Autotools and CMake.

## Risks
Manual file lists can drift from the real module set. Like the DJGPP makefile, limited dependency tracking can produce stale objects after header changes.

## Test/Build Signals
Successful flat make invocation and resulting frontend executables are the main signals.
