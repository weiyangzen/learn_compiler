# Research: sources/nasm/test/get_build_cryptography-primitivestest.sh

## Purpose
Builds the external `cryptography-primitivestest` project under the NASM project-comparison harness so reference and candidate assemblers can be compared on real-world assembly inputs.

## Important APIs/Data Structures
Important shell inputs are exported variables and paths such as `$filelist`, `$PATH`, wrapper NASM variables, logs, and per-project build directories. External commands visible in the script include `git`, `cmake`, `make`, `rm`, `xargs`, and clone sources include `https://github.com/intel/cryptography-primitives.git`.

## Control Flow
The script ensures `$filelist` exists, reuses an existing `cryptography-primitivestest` checkout by hard-resetting it and deleting files listed by the NASM wrapper, or clones the upstream project otherwise. It then clears the file list, configures the project if needed, and runs the project build command.

## Dependencies
Bash, network access for the initial `git clone`, project build tools `git`, `cmake`, `make`, `rm`, `xargs`, a writable `$filelist`, and the wrapper-provided NASM compiler on `PATH`.

## Integration Points
It is sourced by `projtest.sh`, so variables such as `$filelist` and the wrapper `nasm` command come from that caller rather than from this script itself.

## Risks
Key risks are `git reset --hard` and cleanup from `$filelist` are destructive inside the project checkout; upstream project changes can alter coverage or break builds; parallel builds may make wrapper logs order-dependent.

## Test/Build Signals
Signals are successful clone/configure/build exit status, nonempty wrapper logs/file lists when NASM assembled project files, and no leftover modified files after reset/cleanup.
