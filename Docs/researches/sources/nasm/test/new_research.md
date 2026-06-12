# Research: sources/nasm/test/new

## Purpose
Small helper script used by the project-comparison workflow to mark generated files as new outputs.

## Important APIs/Data Structures
Important shell inputs are exported variables and paths such as `$filelist`, `$PATH`, wrapper NASM variables, logs, and per-project build directories. External commands visible in the script include none visible, and clone sources include none visible.

## Control Flow
The helper appends or records file paths passed by the wrapper so the project harness can distinguish newly generated outputs from pre-existing checkout files.

## Dependencies
Bash and wrapper-provided file-list variables; external commands include none visible.

## Integration Points
Used by the local `nasm` wrapper and `projtest.sh` cleanup/comparison pipeline.

## Risks
Key risks are If file recording misses an output, cleanup and comparison can leave stale artifacts or skip an object that should be compared.

## Test/Build Signals
A passing signal is that generated object paths appear in the expected file list and are removed or compared by the surrounding harness.
