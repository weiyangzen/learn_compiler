# Research: sources/rust/src/tools/compiletest/src/runtest/debuginfo.rs

## Purpose
This module runs debuginfo tests under CDB, GDB, or LLDB. It compiles test binaries with debug info, generates debugger scripts from source directives, runs the configured debugger, and validates debugger output.

## Important APIs/Data Structures
- `TestCx::run_debuginfo_test` dispatches by configured `Debugger`.
- `run_debuginfo_cdb_test`, `run_debuginfo_gdb_test`, and `run_debuginfo_lldb_test` build debugger-specific scripts.
- `run_lldb` invokes LLDB through `lldb_batchmode.py`.
- `with_pythonpath_prepended` and `prepend_to_path` prepare debugger helper environments.
- `DebuggerCommands` from `debugger.rs` supplies commands, breakpoints, and check lines.

## Control Flow
Each debugger path compiles the test first and exits early if running compiled tests is disabled. CDB deletes stale PDBs, emits version/natvis/script-load commands, sets breakpoints, and runs `cdb -cf`. GDB parses commands, handles Android/gdbserver specially when an Android cross path is configured, otherwise sets pretty-printer paths, language, breakpoints, and runs batch GDB. LLDB imports Rust helper commands, optionally sets macOS TCC inheritance, writes a script, and launches LLDB through batch-mode Python.

## Dependencies
The file depends on `camino`, `tracing`, `std::process`, `std::ffi`, file and buffered I/O, `DebuggerCommands`, `extract_gdb_version`, and shared `ProcRes`/`Truncated` handling. External dependencies include cdb, gdb, lldb, adb/gdbserver for Android, and scripts under `src/etc`.

## Integration Points
It is dispatched by `TestMode::DebugInfo`. It uses `compile_test`, `make_exe_name`, `compose_and_run`, output dumping, and dynamic library path configuration from the central runner. It also depends on config fields populated during tool discovery, such as debugger paths and versions.

## Risks
- Debugger output and command languages vary by version and platform, making tests fragile.
- Android handling coordinates adb push, port forwarding, gdbserver startup, and host gdb; failures can hang if expected startup text changes.
- Environment propagation for `PYTHONPATH` and `PATH` is partly ambient, which can affect reproducibility.
- CDB/PDB behavior requires stale PDB deletion to avoid misleading type information.

## Test/Build Signals
Passing debuginfo tests require successful compile, successful debugger execution, and all debugger check directives found in order. Version notes printed to stdout are useful signals for diagnosing platform-specific failures.
