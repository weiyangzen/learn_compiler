# Research: sources/valgrind/include/pub_tool_options.h

## Purpose

`pub_tool_options.h` declares core command-line option state and provides macros for parsing tool and core options consistently across early, startup, dynamic, and help modes.

## Important APIs and Data Structures

`Clo_Mode` defines `cloE`, `cloP`, `cloD`, and `cloH`, with combined mode macros `cloEP`, `cloED`, and `cloPD`. APIs include `VG_(set_Clo_Mode)`, `VG_(Clo_Mode)`, `VG_(set_Clo_Recognised)`, `VG_(Clo_Recognised)`, `VG_(process_dynamic_option)`, `VG_(check_clom)`, `VG_(list_clo)`, and `VG_(expand_file_name)`. Parsing macros cover booleans, strings, enum sets, integers, bounded integers, hex values, doubles, exact flags, and string indexes. Exported option globals include verbosity, stats, vgdb settings, XML settings, VEX controls, redzone size, xtree memory settings, backtrace size, below-main display, debug-info retention, fd tracking, and fd modification policy. `VgXTMemory` controls xtree memory profiling mode.

## Control Flow

Option handlers are typically `if`/`else` chains using the parsing macros. Each macro calls `VG_(check_clom)`, marks recognized options, verifies whether the current mode should process the option, parses the value, and calls `VG_(fmsg_bad_option)` on invalid values. Dynamic option handling uses `cloD`; help listing uses `cloH`.

## Dependencies

It includes `pub_tool_basics.h`, `pub_tool_libcbase.h`, `pub_tool_libcprint.h`, and `libvex.h`. It depends on the standalone string/number parsers and bad-option reporting.

## Integration Points

Tool option registration through `VG_(needs_command_line_options)` uses this header to parse arguments consistently. Runtime monitor commands can invoke dynamic option processing. Filename expansion integrates with environment variables, process IDs, and startup working directory behavior.

## Risks

The macros use GNU statement expressions and assign to caller variables. Numeric parsers need explicit bounds checks, which the bounded macros provide. Boolean options without `=yes` or `=no` are treated as errors. Dynamic mode can warn or reject options not declared dynamic. Filename expansion aborts on malformed `%` templates or missing `%q{}` environment variables.

## Test and Build Signals

Signals include option parser golden tests, invalid-value diagnostics, dynamic option changes, `--help-dyn-options`, XML and VEX option effects, filename expansion with `%p`, `%q{}`, and `%%`, and compiler support for GNU macro constructs.
