# Research: sources/valgrind/none/tests/unit_debuglog.c

## Purpose
Unit-tests Valgrind core debug-log printf formatting against libc `vfprintf`, especially `%f`, width, precision, `*`, strings, and integers.

## Important APIs/Data Structures
`VG_(debugLog_vprintf)`, `printf_buf`, `add_to_buf`, `emit`, variadic `run`, and included `coregrind/m_debuglog.c` are the important internal APIs.

## Control Flow
`run` counts `*` format specifiers, prints libc output, runs the same format through debuglog into a buffer, emits it, and reports character counts. `main` runs a table of floating, string, and integer formats.

## Dependencies
Depends on Valgrind core headers, direct inclusion of `m_debuglog.c`, libc formatting, and assertions mapped to libc `assert`.

## Integration Points
Integrates internal core formatting code into a standalone unit executable, giving regression coverage without launching the full tool.

## Risks
Directly including a core source file couples the test to internal symbols and macros. Locale-sensitive formats are intentionally commented out to avoid unstable output.

## Test/Build Signals
Expected stderr compares libc and debuglog output/counts for each format. Build success proves the core formatting code can be compiled in this unit context.
