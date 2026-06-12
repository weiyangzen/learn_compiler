# Research: sources/valgrind/helgrind/tests/filter_xml

## Purpose
This Perl filter normalizes Helgrind XML output for regression tests. It removes volatile metadata and collapses stack frames not relevant to the tool or explicitly requested files.

## Important APIs/Data Structures
`@tool_files` lists `hg_intercepts.c` and `vg_replace_malloc.c`. `%patterns` defines tag/text substitutions for pid, ppid, time, object paths, thread ids, addresses, Valgrind version, copyright, suppressed counts, and pthread suffixes. `%ignore_sections` and `%quiet_ignore_sections` remove noisy XML sections.

## Control Flow
The script reads XML line-by-line. It first skips configured sections, applies global pattern replacements, then buffers `<frame>` blocks and decides whether to print them based on the `<file>` tag. Discarded frame runs become `<frame>...</frame>`.

## Dependencies
It depends on Perl and assumes XML is line-oriented in the expected Valgrind output style. It is not a full XML parser.

## Integration Points
Tests such as XML-mode race checks use this script to compare deterministic XML baselines while preserving frames from Helgrind internals and requested client files.

## Risks
Because it is not XML-structure aware beyond simple line states, formatting changes in Valgrind XML can break filtering. Broad substitutions may normalize useful differences if new tags match existing patterns.

## Test/Build Signals
Successful XML expected-output comparisons, especially for `tc06_two_races_xml`, indicate the filter still tracks current XML output format.
