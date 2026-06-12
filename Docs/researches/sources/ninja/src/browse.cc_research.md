# Research: sources/ninja/src/browse.cc

## Purpose

`browse.cc` launches the Python implementation of `ninja -t browse`. It embeds the generated Python script, connects it to a Python interpreter through stdin, and execs the interpreter with arguments that identify the Ninja command and manifest file.

## Important APIs/Data Structures

- `RunBrowsePython(State*, const char* ninja_command, const char* input_file, int argc, char* argv[])` is the exported entry point.
- `kBrowsePy` comes from generated header `build/browse_py.h`.
- POSIX `pipe`, `fork`, `dup2`, `execvp`, `write`, and `_exit` implement the process handoff.
- `NINJA_PYTHON` names the interpreter to execute.

## Control Flow

The function creates a pipe, forks, and splits responsibilities. In the parent branch, it connects the pipe read end to stdin, builds an argv vector for `NINJA_PYTHON - --ninja-command <ninja> -f <input_file> ...`, and execs Python. In the child branch, it writes the embedded Python script to the pipe write end, excluding the null terminator, then exits. If the exec fails because Python is missing, it prints a browse-specific requirement message.

## Dependencies

This file is POSIX-specific and includes `<unistd.h>`. It depends on generated `build/browse_py.h`, `browse.h`, configured `NINJA_PYTHON`, and a Python runtime capable of running `browse.py`.

## Integration Points

The C++ CLI tool calls `RunBrowsePython` for browse mode. The embedded script then shells back to the Ninja command with `-t query`, so this bridge connects the compiled executable, generated source embedding, and the Python web server.

## Risks

Pipe, fork, or exec failures are reported but not recoverable. The `State*` parameter is unused, which may surprise callers but preserves the tool signature. This path is unavailable on non-POSIX platforms unless alternative code is provided elsewhere. Partial writes to the pipe only print an error and the child exits, leaving Python with truncated source.

## Test/Build Signals

Build signals include successful generation of `build/browse_py.h` and compilation on POSIX. Runtime smoke test: `./ninja -t browse --no-browser -p <port>` should start the Python server and print the server address.
