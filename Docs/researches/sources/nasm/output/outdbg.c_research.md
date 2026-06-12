# Research: sources/nasm/output/outdbg.c

## Purpose

`outdbg.c` implements NASM's diagnostic `dbg` output format. Instead of producing a linkable object, it writes a textual trace of all output-stage calls and, through an embedded debug format, all debug-stage calls. It is intended for NASM development and backend debugging and is compiled only when `OF_DBG` is enabled.

## Important APIs and Data Structures

The exported descriptor is `of_dbg`. It registers the `dbg` short name, text output, `OFMT_KEEP_ADDR`, a default trace debug format, and `dbg_stdmac`.

`struct Section` is a small linked-list entry mapping section names to NASM segment numbers so repeated section declarations return stable segment IDs. `dbgsect` owns that list.

The output callbacks include `dbg_init`, `dbg_reset`, `dbg_out`, `dbg_deflabel`, `dbg_section_names`, `dbg_herelabel`, `dbg_sectalign`, `dbg_directive`, `dbg_cleanup`, and `dbg_pragma`. Debug-stage callbacks are implemented by `debug_debug_form`, including line numbers, labels, macro definitions, include transitions, macro invocation trees, directives, type values, output notifications, and cleanup.

Pragma state includes `dbg_max_data_dump`, `section_labels`, and `subsections_via_symbols`.

## Control Flow

Initialization prints a header with input and output file names and allocates an initial segment for the default unnamed section. Reset prints the pass number and pass type.

Section requests use `dbg_add_section`. A null request sets default bits to 16 and returns the initial segment. Named sections are split at whitespace, looked up in `dbgsect`, allocated if missing, logged, and optionally define a backend section label.

`dbg_out` prints the target location, output type, flags, bitness, instruction offsets, size, instruction-template identity when present, target segment/offset for address records, `wrt`, and relative base. Raw data is dumped in hex and printable ASCII unless it exceeds `dbg_max_data_dump`, in which case only the byte count is printed. It also calls `dbg_legacy_out` to print the legacy decoded view of the same record.

`dbg_deflabel`, `dbg_herelabel`, `dbg_sectalign`, and `dbg_directive` log their inputs. `D_GROUP` is partially emulated by creating a pseudo-section for the first argument. The output format accepts all known directives.

`dbg_pragma` logs all pragmas and handles `maxdump`, `noseclabels`, and `subsections_via_symbols` for the default debug namespace. The embedded debug format logs debug information, including macro trees via `write_macro_inv_list`.

Cleanup calls the active debug format cleanup and frees the section list.

## Dependencies

The file depends on NASM output and debug contracts, instruction-name tables, diagnostic and string helpers, source-location structures, macro debug structures, and pragma/directive metadata. It writes directly to `ofile` with `fprintf` and uses global assembly context such as `inname`, `outname`, `pass_count`, and `pass_type_name`.

## Integration Points

`of_dbg` plugs into the same `struct ofmt` callback table as real object formats, so it is useful for observing backend-facing behavior without changing assembler core code. Its `debug_debug_arr` offers both the trace debug format and `null_debug_form`. Pragmas can be directed at the `dbg` or `dbgdbg` facilities depending on whether they configure output-stage tracing or debug-stage tracing.

The `herelabel` hook can allocate subsections for non-local labels when `subsections_via_symbols` is enabled, approximating Mach-O-style behavior for test visibility.

## Risks

Because this backend is text tracing, changes to formatting can break tests or tools that compare trace output. `dbg_legacy_out` casts legacy data as `int64_t` for address-style records, so it depends on NASM's legacy output macro contract. Unlimited or large `maxdump` values can produce very large outputs. Section-label emission changes symbol flow by calling `backend_label` unless disabled. The debug macro traversal assumes debug macro structures are complete and tree-shaped.

## Test and Build Signals

Build tests should enable `OF_DBG` and confirm the `dbg` output format is listed. Behavioral tests should assemble data, reserves, absolute and relative addresses, labels, directives, pragmas, section changes, macro definitions/invocations, includes, and debug line events. Output tests should check data dumping limits, legacy record summaries, `noseclabels`, `subsections_via_symbols`, invalid `maxdump` diagnostics, and cleanup of repeated section declarations.
