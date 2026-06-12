# Research: sources/valgrind/coregrind/pub_core_libcprint.h

## Purpose
Declares higher-level output and fatal message helpers layered above debug logging.

## Important APIs/Data Structures
Defines `VgLogTo` and `OutputSink`; exports log/XML sink globals, `VG_(init_log_xml_sinks)`, preamble and fork-child logging hooks, elapsed wallclock formatting, missing-program/config-error terminators, and unknown-option reporting.

## Control Flow
Startup initializes output destinations. Later messages route through configured sinks. Fatal configuration paths print diagnostics and stop execution.

## Dependencies
Includes `pub_tool_libcprint.h`.

## Integration Points
Used by command-line parsing, logging, XML output, fork handling, user diagnostics, and report writers.

## Risks
Sink initialization treats errors as fatal. Fork-child handling must avoid corrupting shared output state. Buffer size for elapsed wallclock is asserted.

## Test/Build Signals
Tests should cover fd/file/socket sinks, XML and normal output separation, fork child logging reset, config errors, and timestamp formatting.
