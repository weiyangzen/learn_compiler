# Research: sources/valgrind/tests/filter_xml_frames

## Purpose
This Perl filter removes selected `<frame>...</frame>` records from Valgrind XML output when they appear to describe system-library frames or frames without useful source/function information.

## Important APIs/Data Structures
State variables are `$in_frame`, `$frame`, `$has_source_info`, `$has_function_name`, and `$has_system_obj`. The script operates as a streaming XML-ish block filter rather than a full XML parser.

## Control Flow
Outside a frame it prints lines until `<frame>` begins a buffered block. Inside a frame it accumulates lines, records whether source, function, or system object tags appear, and on `</frame>` prints only frames that are not system-object frames and are not empty of source/function metadata.

## Dependencies
Depends on Perl and on Valgrind XML formatting with frame tags on recognizable lines.

## Integration Points
Used in XML-output regression tests to suppress unstable system-library stack frames while preserving application-relevant frames.

## Risks
Because it is not an XML parser, formatting changes, nested tags, or one-line frames with unexpected order could confuse it. The system-object heuristic only matches `/lib` and `/usr/lib` prefixes.

## Test/Build Signals
The signal is stable XML diff output after filtering; a syntax error or broken state machine would surface as regression failures.
