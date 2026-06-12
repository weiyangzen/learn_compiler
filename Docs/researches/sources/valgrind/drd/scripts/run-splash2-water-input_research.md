# Research: sources/valgrind/drd/scripts/run-splash2-water-input

## Purpose
Feeds a fixed interactive input stream to the SPLASH-2 water benchmark so it can be driven non-interactively by the wrapper script.

## Important APIs/Data Structures
small helper with no major exported API; behavior is encoded in its command pipeline or single-purpose declarations.

## Control Flow
The script runs top-to-bottom through shell/Perl/sed-style commands. Important commands or branches observed: `cat`, `1.5e-16`, `-1`, `EOF`.

## Dependencies
invokes shell tools/commands such as `cat`, `1.5e-16`, `-1`, `EOF`.

## Integration Points
Integrated as a developer/benchmark utility outside the normal unit-test build; it exercises Valgrind tools against larger external workloads.

## Risks
external downloads/build prerequisites and hard-coded paths make the script sensitive to network and host setup.

## Test/Build Signals
No direct `Makefile.am` entry was found in the listed subset; treat as helper or manually invoked asset.
