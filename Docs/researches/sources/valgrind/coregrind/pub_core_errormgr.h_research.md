# Research: sources/valgrind/coregrind/pub_core_errormgr.h

## Purpose
Declares core error management, suppression loading, reporting, and error-count interfaces.

## Important APIs/Data Structures
Defines negative `CoreErrorKind` values for fd/thread-related core errors and exports suppression, reporting, action query, count, and stats functions.

## Control Flow
Startup or option parsing adds suppression files, then loads them. Runtime records errors through tool/core contracts. Shutdown prints summaries, suppressions, XML counts, or last error depending on options.

## Dependencies
Includes `pub_tool_errormgr.h`.

## Integration Points
Connects tools, fd leak tracking, option handling, XML/text output, suppressions, and process exit-code decisions.

## Risks
Core error kinds must remain negative to avoid tool error collisions. Reporting behavior depends on verbosity, XML mode, and `show_error_list` semantics.

## Test/Build Signals
Suppression parsing, fd error reporting, XML output, error limits, generated suppressions, and summary counts should be covered.
