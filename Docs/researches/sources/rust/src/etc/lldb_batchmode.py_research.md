# Research: sources/rust/src/etc/lldb_batchmode.py

## Purpose

This Python script provides a GDB-like batch mode for LLDB. It reads a file of LLDB commands and executes them sequentially while forcing synchronous process execution, so commands after `run` or `continue` wait until the target stops before being evaluated.

## Important APIs/Data Structures

- Environment variable `LLDB_BATCHMODE_TARGET_PATH` supplies the executable to debug.
- Environment variable `LLDB_BATCHMODE_SCRIPT_PATH` supplies the command script.
- `DEBUG_OUTPUT` controls verbose internal logging.
- `breakpoint_callback(frame, bp_loc, dict)` selects the thread and frame that hit a breakpoint and returns `True` to stop.
- `new_breakpoints` stores breakpoint ids noticed by the listener but not yet registered with the callback.
- `registered_breakpoints` prevents duplicate callback registration.
- `execute_command(command_interpreter, command)` runs one LLDB CLI command through `SBCommandInterpreter.HandleCommand`.
- `start_breakpoint_listener(target)` listens for newly added breakpoints and queues their ids.
- `start_watchdog()` starts a 30-second timeout thread that interrupts the main thread.
- `main()` creates the LLDB debugger, target, listener, command interpreter, and command execution loop.

## Control Flow

`main()` validates required environment variables, prints context, starts the watchdog, creates an `SBDebugger`, disables async mode, and creates a target for the supplied executable. It then starts a breakpoint listener and reads commands from the script file.

Before `run`, `r`, or `process launch` commands, the loop sleeps briefly so breakpoint-added events can be processed. Non-empty lines are passed to `execute_command`. That function prints the command, executes it, prints normalized output on success, and registers callbacks for any newly observed breakpoints by issuing `breakpoint command add -F breakpoint_callback <id>`.

The breakpoint callback prints a hit message, selects the stopped thread and frame, and allows the stop. The watchdog interrupts the main thread if the script runs too long.

## Dependencies

- LLDB's Python module and SB API.
- Python standard library modules `os`, `sys`, `threading`, `re`, `time`, and `thread` or `_thread`.
- A target executable and readable command script provided through environment variables.
- LLDB command language compatibility with the commands in the script file.

## Integration Points

- Used by debugger-oriented Rust tests that need deterministic command sequencing in LLDB.
- Works around LLDB `-s`/`-S` behavior where commands following `run` may execute before the process stops.
- Callback registration integrates command-script breakpoints with Python frame selection logic.

## Risks

- `DEBUG_OUTPUT` is set to `True`, so debug logs are always emitted unless edited.
- The watchdog timeout is hard-coded to 30 seconds, which can be too short for slow machines or complex debug sessions.
- `script_file.close()` is called in `finally`, but `script_file` may be undefined if `open()` fails before assignment.
- Breakpoint listener state is global and not synchronized; race windows are mitigated by sleeps but not eliminated.
- Callback registration uses an LLDB command string that depends on Python callback name visibility.
- The script handles only a few launch command spellings specially before sleeping.

## Test/Build Signals

- Smoke validation requires an LLDB-installable Python environment, a tiny executable, and a command script with `break`, `run`, and `print`.
- Expected success shows command echoing, breakpoint hit output, selected frame behavior, and synchronous evaluation after launch.
- Failure signals include missing environment variables, target creation errors, script read errors, LLDB command errors, and watchdog timeout.
