# Research: sources/valgrind/coregrind/m_options.c

## Purpose

`m_options.c` defines core command-line option state, tracks command-line parsing mode, expands option-provided file names, lists dynamically changeable options, and decides whether Valgrind should trace a child process across exec/spawn based on trace-children options and skip patterns.

## Important APIs/data structures

- `clo_mode` and `clo_recognised` track the current option-processing mode and whether a parser recognized the current option.
- `VG_(set_Clo_Mode)`, `VG_(Clo_Mode)`, `VG_(set_Clo_Recognised)`, `VG_(Clo_Recognised)`, and `VG_(check_clom)` are the parser-state API.
- The file defines many global `VG_(clo_*)` defaults: tool name, verbosity, XML/log names, vgdb behavior, tracing flags, redzone settings, heap profiling, scheduling, stack sizes, debuginfo controls, xtree memory settings, and platform-specific flags.
- `VG_(expand_file_name)` expands `%p`, `%n`, `%%`, and `%q{ENV}` in file-name options and makes relative paths absolute against the startup working directory.
- `VG_(list_clo)` and `VG_(list_dynamic_options)` print dynamic option names with 80-column wrapping.
- `VG_(should_we_trace_this_child)` applies `--trace-children`, `--trace-children-skip`, and `--trace-children-skip-by-arg`.

## Control flow

Option parsing code sets `clo_mode`, processes an argument, and calls `VG_(check_clom)` with allowed modes and recognition status. When an option is recognized, the file records recognition, rejects non-dynamic options during dynamic processing, prints dynamic handling messages at normal verbosity, and contributes dynamic options to help output when in help-listing mode.

`VG_(expand_file_name)` validates the input format, rejects empty names and leading `~`, scans the format string, grows its output buffer as expansions require, substitutes process ID, per-process sequence number, environment variable values, and literal percent signs, then prefixes the startup working directory for relative output. Errors call `VG_(fmsg_bad_option)` and exit.

`VG_(should_we_trace_this_child)` first handles null/empty names and the global `--trace-children` flag. If tracing is enabled, it splits comma-separated skip pattern lists, copies each pattern into temporary Valgrind-allocated memory, matches executable name or child arguments with `VG_(string_match)`, and returns `False` on the first skip match.

## Dependencies

The module uses core basics, VKI constants, option declarations, assertions, libc string/memory/file/process helpers, core printing, core allocation, sequence matching, and the address-space manager include. File expansion depends on `VG_(get_startup_wd)`, `VG_(getpid)`, `VG_(getenv)`, `VG_(malloc)`, `VG_(realloc)`, `VG_(free)`, and formatted printing helpers.

## Integration points

- Other core modules read the exported `VG_(clo_*)` globals directly, including allocator redzone/profile settings and redirection tracing flags.
- Dynamic option processing calls `VG_(process_dynamic_option)` through `VG_(list_dynamic_options)`.
- Spawn/exec handling uses `VG_(should_we_trace_this_child)` to decide whether a child remains under Valgrind.
- Error reporting routes bad option formats through `VG_(fmsg_bad_option)`, which terminates parsing.

## Risks

- `VG_(expand_file_name)` treats leading `~` as fatal even if a user intended a literal filename.
- The `%q{ENV}` path intentionally leaks a temporary message on fatal error because the process exits.
- `VG_(should_we_trace_this_child)` allocates a temporary pattern per comma field; malformed repeated commas are skipped but empty patterns end processing for that option string.
- `VG_(check_clom)` depends on correct mode masks from each option parser; a wrong mask can make dynamic behavior too permissive or too restrictive.
- Many globals are platform-conditional, so declarations in headers must remain synchronized with build targets.

## Test/build signals

Build signals include successful compilation across Linux/Android/nanomips and debuginfod conditionals. Tests should cover option recognition in normal, dynamic, and help modes; filename expansion for `%p`, `%n`, `%%`, `%q{}` and relative paths; fatal expansion errors; trace-children disabled/enabled paths; executable skip pattern matches; argument skip pattern matches; and dynamic option listing output wrapping.
