# Research: sources/valgrind/drd/scripts/run-splash2

## Purpose
Coordinates building and running SPLASH-2 benchmark programs under configurable Valgrind tools with cache-size-aware parameters.

## Important APIs/Data Structures
small helper with no major exported API; behavior is encoded in its command pipeline or single-purpose declarations.

## Control Flow
The script runs top-to-bottom through shell/Perl/sed-style commands. Important commands or branches observed: `run_test()`, `rm`, `echo`, `print_runtime_ratio`, `$VG`, `cd`, `gzip`, `run_test`.

## Dependencies
uses DRD annotations/client requests, process/fork behavior; invokes shell tools/commands such as `run_test()`, `rm`, `echo`, `print_runtime_ratio`, `$VG`, `cd`, `gzip`, `run_test`.

## Integration Points
Integrated as a developer/benchmark utility outside the normal unit-test build; it exercises Valgrind tools against larger external workloads.

## Risks
client annotations must remain paired and correctly scoped or they can hide real races or create false positives; external downloads/build prerequisites and hard-coded paths make the script sensitive to network and host setup.

## Test/Build Signals
No direct `Makefile.am` entry was found in the listed subset; treat as helper or manually invoked asset.
