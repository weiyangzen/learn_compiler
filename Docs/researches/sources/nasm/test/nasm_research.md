# Research: sources/nasm/test/nasm

## Purpose
Wrapper script used by project-comparison tests to run two NASM binaries and record generated object files.

## Important APIs/Data Structures
Important shell inputs are exported variables and paths such as `$filelist`, `$PATH`, wrapper NASM variables, logs, and per-project build directories. External commands visible in the script include `rm`, and clone sources include none visible.

## Control Flow
The wrapper receives NASM-style arguments, runs the reference assembler and candidate assembler around the same invocation, records generated object paths in the project file list, and preserves logs for comparison by the parent harness.

## Dependencies
Bash plus wrapper environment variables from `projtest.sh`, including reference/candidate NASM paths and log/file-list locations. External commands include `rm`.

## Integration Points
Placed at the front of `PATH` by `projtest.sh`, it intercepts project build-system calls to `nasm` without patching the project sources.

## Risks
Key risks are Argument forwarding, output-file detection, and logging must match real NASM behavior closely or project builds can fail for wrapper reasons rather than assembler differences.

## Test/Build Signals
Signals are successful project builds through the wrapper, recorded output files, and logs that show both assemblers were invoked with the same arguments.
