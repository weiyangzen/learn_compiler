# Research: sources/valgrind/coregrind/m_gdbserver/valgrind-monitor-def.py

## Purpose
`valgrind-monitor-def.py` defines a GDB Python command hierarchy that wraps Valgrind gdbserver monitor commands. It gives users typed commands such as `valgrind`, `memcheck`, `helgrind`, `callgrind`, and `massif` instead of requiring raw `monitor ...` invocations.

## Important APIs/data structures
- `_Debug_Valgrind_Execute_Monitor` registers `set debug valgrind-execute-monitor`.
- `gdb_execute_monitor` sends `monitor <command>` to GDB and handles the expected `v.kill` remote-close case.
- `Valgrind_Command`, `Valgrind_Prefix_Command`, and `Valgrind_Prefix_Exec_Command` are base classes for command behavior.
- `Vinit` is a decorator that registers GDB command classes using tool name, monitor name, command class, completion class, and prefix status.
- `eval_execute` and `eval_execute_2` parse GDB expressions and format evaluated arguments before sending monitor commands.
- Argument-specialized classes include `Valgrind_ADDR`, `Valgrind_ADDR_opt`, and `Valgrind_ADDR_LEN_opt`.
- Command groups cover general Valgrind commands, Memcheck memory/leak commands, Helgrind lock/history commands, Callgrind commands, and Massif snapshot commands.

## Control flow
When sourced by GDB, class decorators instantiate command classes immediately, registering them into GDB's command table. Invoking a command either forwards the raw suffix to `monitor`, evaluates one or two GDB expressions first, or displays prefix help when no subcommand is provided. Aliases such as `vg`, `v`, `mc`, `hg`, `cg`, and `ms` are registered through `def_alias`.

## Dependencies
The script depends on GDB's Python API (`gdb.Parameter`, `gdb.Command`, `gdb.execute`, `gdb.parse_and_eval`, `gdb.GdbError`), Python `typing.Callable`, `enum.Enum`, and `re`. The top-level docstring states it requires GDB version 9.1 or newer because command names may contain dots.

## Integration points
The script is a client-side front end for monitor commands implemented by Valgrind gdbserver. Its command names and help text must stay aligned with the monitor command set reported by `monitor help debug` and tool-specific monitor implementations.

## Risks
The wrapper trusts GDB expression evaluation before formatting monitor arguments, so syntax errors are surfaced as GDB Python errors. `eval_execute_2` formats both evaluated arguments with `format_fn1`, which should be reviewed because it receives a `format_fn2` parameter. Command registration occurs at import time, so duplicate class names or aliases can produce noisy but trapped re-source behavior.

## Test/build signals
Validation requires sourcing the script in GDB 9.1 or newer during a Valgrind gdbserver session. Useful checks include `help valgrind`, aliases, expression-evaluated address commands such as `memcheck xb &p sizeof(p)`, prefix help behavior, `v.kill` remote-close handling, and representative commands for Memcheck, Helgrind, Callgrind, and Massif.
