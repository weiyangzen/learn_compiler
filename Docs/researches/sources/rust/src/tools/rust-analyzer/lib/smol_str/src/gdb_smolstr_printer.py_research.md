# Research: sources/rust/src/tools/rust-analyzer/lib/smol_str/src/gdb_smolstr_printer.py

## Purpose
Provides a GDB pretty-printer for `smol_str::SmolStr`, making debugger output display the logical string rather than internal enum layout.

## Important APIs/data structures
Defines `SmolStrProvider`, `SmolStrSubPrinter`, and `SmolStrPrettyPrinter`. It recognizes the Rust struct name `smol_str::SmolStr`, inspects the inner `Repr` enum, and handles `Inline`, `Static`, and `Heap` variants.

## Control flow
Registration occurs at import time via `register_printers`. For inline strings, it parses the `InlineSize::_Vn` discriminant and reads bytes from `buf`. For static strings, it returns the inner str. For heap strings, it follows the `Arc<str>` fat pointer layout and reads memory after atomic strong/weak counters.

## Dependencies
Depends on GDB Python modules `gdb` and `gdb.printing`, plus `re` for parsing enum variant names. It assumes Rust debug info layout for this crate.

## Integration points
`src/lib.rs` references this file through `#![debugger_visualizer(gdb_script_file = "gdb_smolstr_printer.py")]`, so compatible debuggers can load it as part of crate metadata.

## Risks
The heap path depends on internal `Arc<str>` layout and GDB field names, which may change across compiler versions. Errors are converted into display strings rather than propagating, useful for debugging but easy to overlook.

## Test/build signals
No automated tests. Manual signal is loading the script in GDB and inspecting inline, static, and heap `SmolStr` values.
