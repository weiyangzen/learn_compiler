# Research: sources/valgrind/coregrind/pub_core_execontext.h

## Purpose
Declares the core `ExeContext` abstraction: deduplicated, long-lived stack traces used for errors, profiling, and execution trees.

## Important APIs/Data Structures
Defines `VG_DEEPEST_BACKTRACE` and exports stats printing, range archiving, and `VG_(get_ExeContext_StackTrace)`.

## Control Flow
Stack capture code creates/reuses `ExeContext` objects. Debuginfo unload or archive events can freeze contexts by epoch. Consumers retrieve the raw stack trace for reporting.

## Dependencies
Includes `pub_tool_execontext.h`.

## Integration Points
Used by error manager, xtree, stacktrace, debuginfo epoch handling, and tool-facing context APIs.

## Risks
Backtrace depth limits can truncate diagnostics. Epoch archiving must happen before debug info disappears or later symbolization becomes invalid.

## Test/Build Signals
Tests should cover context deduplication, maximum-depth traces, stats output, and archive behavior across unloads or mapping changes.
