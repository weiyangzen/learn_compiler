# Research: sources/yasm/splint.sh

## Purpose
Developer static-analysis driver running Splint over a fixed set of Yasm frontend, library, architecture, debug-format, list-format, and object-format sources.

## Important APIs/Data Structures
The script is a single `splint` invocation with warning policy switches, include paths, defines, and a curated source-file list.

## Control Flow
The script runs sequential shell commands, derives paths or options, invokes external tools, and uses process status to report success or failure.

## Dependencies
Depends on POSIX shell behavior and the external commands named in the script.

## Integration Points
Integrated as a developer or test harness script invoked from the build/test workflow rather than linked into Yasm.

## Risks
Unquoted paths, tool availability, environment variables, and old portability idioms are the main risks.

## Test/Build Signals
A clean zero exit status and expected printed diagnostics are the main signals.
