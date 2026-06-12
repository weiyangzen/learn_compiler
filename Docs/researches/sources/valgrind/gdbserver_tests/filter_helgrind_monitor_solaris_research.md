# Research: sources/valgrind/gdbserver_tests/filter_helgrind_monitor_solaris

## Purpose
Perl filter that removes Solaris Helgrind lock records except the lock associated with data symbol `mx`.

## Important APIs/Data Structures
Maintains `$lock_start_line` and `$skip_to_closing_line` state while matching `Lock ga ... {`, `Address ... data symbol "..."`, and closing brace lines.

## Control Flow
The filter scans stdin line by line. When a lock block starts, it suppresses output until it sees an address line. If the data symbol is `mx`, it prints the saved block header and address line and resumes normal output; otherwise it skips until the closing brace.

## Dependencies
Depends on Perl with `strict` and `warnings`, and on the textual structure of Helgrind monitor lock records.

## Integration Points
Called by `filter_helgrind_monitor` only on Solaris to stabilize lock-report output.

## Risks
The parser is line-oriented and format-specific. Any Helgrind output change to lock block syntax or address descriptions can keep or drop the wrong lines.

## Test/Build Signals
Expected signal is Solaris monitor output where only the relevant `mx` lock record remains.
