# Research: sources/nasm/test/projtest.sh

## Purpose
Compares a reference NASM and candidate NASM by building an external project through wrapper scripts and comparing produced objects.

## Important APIs/Data Structures
Important shell inputs are exported variables and paths such as `$filelist`, `$PATH`, wrapper NASM variables, logs, and per-project build directories. External commands visible in the script include `rm`, `mktemp`, `objdump`, `realpath`, `which`, `tee`, and clone sources include none visible.

## Control Flow
The script resolves the test directory, selects a reference NASM and candidate NASM, loads the project-specific `get_build_*.sh`, exports wrapper variables, builds the chosen project through the local wrapper, and then compares generated object files from both assemblers.

## Dependencies
Bash plus external tools `rm`, `mktemp`, `objdump`, `realpath`, `which`, `tee`, a reference `nasm`, a candidate NASM executable, and one project-specific build helper matching the requested project name.

## Integration Points
This is the top-level external-project comparison harness for the NASM test directory; project helper scripts are sourced beneath it.

## Risks
Key risks are The workflow runs external project build systems and uses a wrapper on `PATH`, so path ordering, cleanup state, and object-file nondeterminism can affect results.

## Test/Build Signals
Signals are a successful project build, object-like files recorded in the file list, and equality between reference and candidate assembler outputs after allowed filtering.
