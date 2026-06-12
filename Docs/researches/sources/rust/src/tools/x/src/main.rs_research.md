# Research: sources/rust/src/tools/x/src/main.rs

Purpose

This binary lets users run Rust bootstrap commands from any subdirectory of a checkout. It searches upward for `x.py` and delegates to the checkout's preferred wrapper script or directly to Python for older checkouts.

Important APIs/Data Structures

- `python()` searches `PATH` for `python`, then `python3`, then `python2`.
- `x_command(dir)` is platform-specific: Windows uses `powershell.exe ./x.ps1`, Unix uses the checkout `x` script.
- `exec_or_status` uses Unix `CommandExt::exec` where available and `status` elsewhere.
- `handle_result` reports invocation errors or exits with the child status.

Control Flow

`main` handles `--wrapper-version` by printing the package version. Otherwise it obtains the current directory, walks ancestors, and looks for `x.py`. At the first checkout root, it prefers an `x`/`x.ps1` wrapper when present, passes through all user arguments, sets the current directory to the root, and executes or waits on the command. If no checkout is found, it prints an error and exits 1.

Dependencies

The tool uses only standard library modules for environment inspection, path handling, process execution, and Unix `exec`. Runtime dependencies are Python for older checkouts and shell/PowerShell wrapper scripts for newer checkouts.

Integration Points

It integrates with Rust bootstrap by delegating to the repository-local `x` script or `x.py`, preserving command-line arguments and root working directory. `--wrapper-version` supports wrapper version introspection.

Risks

PATH probing for Python is manual and extension-aware; unusual launcher setups may not be found. On Unix, successful `exec` replaces the wrapper process, so cleanup after delegation cannot run. The search stops at the first ancestor with `x.py`, which matters in nested checkouts.

Test/Build Signals

Build success is standard Cargo compilation. Runtime signals include `x --wrapper-version`, successful delegation inside a Rust checkout, and the expected error when run outside any checkout.
