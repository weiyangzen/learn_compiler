# Research: sources/valgrind/drd/scripts/run-matinv

## Purpose
Runs the matrix-inversion test repeatedly under Valgrind/DRD-like command lines to gather timing or race-detection behavior.

## Important APIs/Data Structures
small helper with no major exported API; behavior is encoded in its command pipeline or single-purpose declarations.

## Control Flow
The script runs top-to-bottom through shell/Perl/sed-style commands. Important commands or branches observed: `rm`, `measure_runtime`, `echo`, `print_runtime_ratio`.

## Dependencies
uses DRD annotations/client requests; invokes shell tools/commands such as `rm`, `measure_runtime`, `echo`, `print_runtime_ratio`.

## Integration Points
Integrated as a developer/benchmark utility outside the normal unit-test build; it exercises Valgrind tools against larger external workloads.

## Risks
client annotations must remain paired and correctly scoped or they can hide real races or create false positives; external downloads/build prerequisites and hard-coded paths make the script sensitive to network and host setup.

## Test/Build Signals
No direct `Makefile.am` entry was found in the listed subset; treat as helper or manually invoked asset.
