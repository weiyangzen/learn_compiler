# Research: sources/llvm-project/polly/lib/External/isl/libisl-gdb.py

## Purpose
Provides GDB pretty-printers for libisl objects so developers can inspect isl values and names during debugging sessions.

## Important APIs/Data Structures
- Visible entry points/functions/classes: `IslObjectPrinter`, `__init__`, `to_string`, `display_hint`, `IslIntPrinter`, `__init__`, `to_string`, `display_hint`, `IslPrintCommand`, `__init__`, `invoke`, `str_lookup_function`

## Control Flow
- GDB loads the module, registers pretty-printer classes/functions, and dispatches printer logic based on the inspected value types.

## Dependencies
- Python imports: `gdb`, `re`
- Frequent local/external calls visible in this file: `str`, `parse_and_eval`, `lookup_type`, `pointer`, `cast`, `isl_printer_to_str`, `isl_printer_get_str`, `isl_printer_free`, `print`, `group`

## Integration Points
- Integrated into Polly through the vendored isl library. Public-facing behavior reaches Polly through isl APIs, while many files here are private implementation or generator templates.

## Risks
- Primary risk is treating this file as standalone; its behavior is defined by the build/test consumer that includes or executes it.

## Test/Build Signals
- Build signal is successful compilation of vendored isl within Polly; behavioral signal comes from isl/Polly tests that exercise the affected geometry, printing, schedule, or conversion path.

## Local Notes
- Source footprint: 100 lines in `libisl-gdb.py`.
- Local comment signal: GDB Pretty Printers for most isl objects
- Local comment signal: Cast val to a void pointer to stop gdb using this pretty
- Local comment signal: printer for the pointer which would lead to an infinite loop.
