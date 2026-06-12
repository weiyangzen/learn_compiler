# Research: sources/valgrind/helgrind/tests/tc06_two_races.c

## Purpose
This test creates two independent races plus one protected counter, checking that Helgrind can report both unprotected conflicts.

## Important APIs/Data Structures
Globals `unprot1`, `unprot2`, and `prot` are modified by parent and child. Mutex `mu` protects only `prot`.

## Control Flow
Both threads increment `unprot1`, then lock/increment/unlock `prot`, then increment `unprot2`. The parent joins the child afterward.

## Dependencies
It depends on pthreads and standard error handling.

## Integration Points
It has both text and XML test variants in `Makefile.am`, so it also exercises `filter_xml`.

## Risks
Depending on history level and scheduling, report ordering can vary, which expected files must account for.

## Test/Build Signals
Expected output reports races on `unprot1` and `unprot2`, and no race on `prot`.
