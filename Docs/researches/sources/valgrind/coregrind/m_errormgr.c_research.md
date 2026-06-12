# Research: sources/valgrind/coregrind/m_errormgr.c

## Purpose

This file manages Valgrind error reporting, duplicate detection, suppression parsing/matching, suppression generation, XML/text presentation, and error statistics. It is the central policy layer between tool-reported errors, core file-descriptor errors, execution contexts, command-line options, and user-visible diagnostics.

## Important APIs/Data Structures

- `struct _Error` stores list linkage, unique XML id, occurrence count, suppression pointer, thread id, error kind, `ExeContext*`, address, string, and tool-specific `extra`.
- `struct _Supp` stores suppression name, source file/line, caller pattern list, suppression kind, optional string, and tool-specific `extra`.
- `SuppLoc` describes suppression stack frames as function, object, source, wildcard, or invalid entries.
- Public getters expose error and suppression fields: `VG_(get_error_where)`, `VG_(get_error_kind)`, `VG_(get_error_address)`, `VG_(get_error_string)`, `VG_(get_error_extra)`, `VG_(get_supp_kind)`, `VG_(get_supp_string)`, and related counters.
- Main entry points are `VG_(maybe_record_error)`, `VG_(unique_error)`, `VG_(load_suppressions)`, `VG_(add_suppression_file)`, `VG_(show_all_errors)`, `VG_(show_last_error)`, `VG_(show_error_counts_as_XML)`, and `VG_(print_errormgr_stats)`.
- `IPtoFunOrObjCompleter` lazily expands stack IPs into function/object/source names for suppression matching.

## Control Flow

`VG_(maybe_record_error)` first applies global error limits and thread-local disablement, then records an execution context, searches the existing error list with resolution that can degrade after many errors, and either increments an existing record or allocates a new `Error`. New errors have tool/core `extra` data updated and copied, are tested against suppressions, and are either counted and printed or counted as suppressed.

`VG_(unique_error)` constructs and optionally prints a non-deduplicated error, still honoring thread disablement and suppressions. `pp_Error` handles XML versus text formatting, calls tool/core pre-print and print hooks, optionally shows thread names, and then calls `do_actions_on_error` for vgdb, suppression generation, and exit-on-first-error. `VG_(show_all_errors)` prints summaries, used suppressions, and optionally all contexts sorted by count using a simple repeated-minimum scan.

Suppression loading reads each configured file, parses `{ name tool:supp callers }` blocks, delegates tool-specific suppression recognition and extra fields, accepts core fd suppressions, validates stack patterns, and links accepted suppressions into the global list. Matching first checks suppression kind, then lazily completes stack IPs and uses `VG_(generic_match)` with `...` as a star wildcard and function/object/source comparisons as pattern predicates.

## Dependencies

- Execution contexts from `pub_core_execontext.h` provide stack identity and stack traces.
- Debug info APIs provide function, object, source, line, and inline-frame names.
- Tool interface callbacks are accessed through `VG_TDICT_CALL` for tool-specific equality, printing, suppression recognition, matching, extra data, and suppression use updates.
- Options such as `VG_(clo_xml)`, `VG_(clo_error_limit)`, `VG_(clo_gen_suppressions)`, `VG_(clo_backtrace_size)`, and `VG_(clo_read_inline_info)` drive behavior.
- File, memory, xarray, sequence-matching, gdbserver, translate, threadstate, and syswrap headers provide parsing, allocation, matching, diagnostics, thread metadata, and core fd error callbacks.

## Integration Points

Tools integrate by setting `VG_(needs).tool_errors` and implementing the tool dictionary functions used here. Core file-descriptor errors integrate through `fd_*` callbacks. `m_execontext.c` supplies context interning and comparison. Suppression files integrate through `VG_(clo_suppressions)` and can be extended after initial load with `VG_(add_suppression_file)`. XML output integrates with Valgrind protocol tags for errors, error counts, suppression counts, and summaries.

## Risks

The global linked lists and counters are simple mutable state, so correctness depends on coregrind's serialization assumptions. Suppression parsing exits the process on syntax or open errors rather than recovering. Resolution degradation after many errors can merge contexts that high-resolution comparison would separate. Suppression matching is debug-info dependent; missing symbols become `???`, and source matching uses line information only when present. XML suppression generation has a noted raw CDATA `]]>` escaping weakness.

## Test/Build Signals

Build signals include successful compilation with all tool dictionary macros and fd core-error callbacks available. Runtime signals include accurate counts for found/shown/suppressed errors, duplicate coalescing by `VgRes`, valid suppression parsing failures with line numbers, correct XML/text output, working `--gen-suppressions`, and useful `VG_(print_errormgr_stats)` counts for error-list and suppression-list searches.
