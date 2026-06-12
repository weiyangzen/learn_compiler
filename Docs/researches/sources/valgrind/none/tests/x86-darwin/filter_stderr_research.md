# Research: sources/valgrind/none/tests/x86-darwin/filter_stderr

## Purpose
Normalizes Darwin x86 stderr by stripping Valgrind pid prefixes and replacing raw addresses while preserving lines needed by bug tests.

## Important APIs/Data Structures
`dirname`, `perl`, and regular expressions are the core shell tools.

## Control Flow
The script removes `==pid==`, `--pid--`, and `**pid**` prefixes, then replaces hexadecimal addresses with `0x........`.

## Dependencies
Depends on Perl and POSIX shell.

## Integration Points
It is the stderr filter for x86-Darwin tests and explicitly avoids deleting `--` lines because bug345887-style output may depend on them.

## Risks
Overbroad address filtering could hide useful details, but the current patterns are focused on nondeterministic ids and addresses.

## Test/Build Signals
Success is deterministic normalized stderr for expected-output comparison.
