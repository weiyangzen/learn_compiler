# Research: sources/nasm/tools/Nindent

## Purpose
Tiny shell wrapper that invokes GNU indent with NASM project formatting defaults.

## Important APIs/Data Structures
Command-line interface is all arguments passed through to indent. Fixed options are -npro -linux -i4 -nut.

## Control Flow
The script execs indent directly, replacing the shell process and forwarding all user-supplied paths/options.

## Dependencies
Depends on /bin/sh and an indent executable on PATH.

## Integration Points
Used by maintainers or formatting automation to normalize C source formatting with repository style.

## Risks
If indent is missing or is a different implementation, formatting output can differ. The exec means no cleanup or fallback runs after failure.

## Test/Build Signals
Build/test signal is command exit status from indent and resulting source diffs.
