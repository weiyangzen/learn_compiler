# Research: sources/valgrind/none/tests/solaris/filter_coredump_many_threads_post

## Purpose
Normalizes mdb post-test output for the many-thread Solaris core dump test.

## Important APIs/Data Structures
Shell pipeline APIs are `/usr/bin/mdb`, `perl`, and `sed`. It uses mdb dcmds `::status` and `::stacks` against `vgcore.*`.

## Control Flow
The script prints a status section, runs mdb, removes variable file and address details, drops threading-model noise, then prints a stack section with normalized frame names and thread table spacing.

## Dependencies
Depends on Solaris mdb, Perl-compatible regular expressions, sed, and the presence of a `vgcore.*` file from the paired test.

## Integration Points
It is part of the post-test verification path because normal stderr filters are not applied to post commands. It turns inherently variable debugger output into stable expected output.

## Risks
Pattern changes in mdb output, localized diagnostics, or multiple matching core files can make the filter unstable. The pipeline assumes mdb accepts the generated Valgrind core.

## Test/Build Signals
A useful signal is deterministic `---Status---` and `---Stacks---` output with addresses elided and libc frame names normalized.
