# Research: sources/valgrind/drd/scripts/download-and-build-firefox

## Purpose
Automates downloading, configuring, and building the old Firefox 3.0 source tree as a heavyweight DRD workload.

## Important APIs/Data Structures
small helper with no major exported API; behavior is encoded in its command pipeline or single-purpose declarations.

## Control Flow
The script runs top-to-bottom through shell/Perl/sed-style commands. Important commands or branches observed: `export`, `echo`, `rm`, `mkdir`, `cd`, `cat`, `.`, `mk_add_options`, `ac_add_app_options`, `ac_add_options`, `EOF`, `make`.

## Dependencies
invokes shell tools/commands such as `export`, `echo`, `rm`, `mkdir`, `cd`, `cat`, `.`, `mk_add_options`, `ac_add_app_options`, `ac_add_options`.

## Integration Points
Integrated as a developer/benchmark utility outside the normal unit-test build; it exercises Valgrind tools against larger external workloads.

## Risks
external downloads/build prerequisites and hard-coded paths make the script sensitive to network and host setup.

## Test/Build Signals
No direct `Makefile.am` entry was found in the listed subset; treat as helper or manually invoked asset.
