# Research: sources/valgrind/helgrind/tests/filter_bug392331

## Purpose
This shell filter normalizes Helgrind stderr for the `bug392331` C++ condition-variable regression. It removes standalone ellipsis lines that differ between Fedora and RHEL outputs.

## Important APIs/Data Structures
The script pipes its arguments through `./filter_stderr "$@"` and then through `sed '/^   \\.\\.\\./d'`.

## Control Flow
Execution is linear: run the common stderr filter, then delete lines that consist of an indented backtrace ellipsis.

## Dependencies
It depends on the sibling `filter_stderr` script and POSIX shell/sed.

## Integration Points
The `bug392331.vgtest` path uses this filter to make expected stderr stable across distributions with different pthread condition-variable stack traces.

## Risks
It removes all matching ellipsis lines, not just the first stanza, so over-filtering could hide meaningful stack-frame shape changes.

## Test/Build Signals
Passing is reflected by stable `bug392331.stderr.exp` comparison across systems that include or omit the ellipsis line.
