# Research: sources/meson/mesonbuild/mesonmain.py

## purpose

`mesonmain.py` is Meson's top-level command dispatcher. It installs Meson's pathlib workaround, defines global error handling, registers subcommands, handles internal backend helper invocations, and provides the executable entry point.

## important APIs/data structures

- `CommandLineParser` builds the `meson` argparse tree and maps command names/aliases to parsers.
- `errorhandler(e, command)` converts exceptions to Meson exit codes and diagnostics.
- `run(original_args, mainfile)` is the main dispatcher used by launchers.
- `run_script_command(script_name, script_args)` dispatches `--internal` helper scripts.
- `validate_original_args(args)` rejects duplicate built-in options passed as both long options and `-D`.
- `main()` resolves the launcher path and calls `run()`.

## control flow

At import time, the module replaces `sys.modules['pathlib']` with Meson's `_pathlib`. `run()` optionally turns Meson deprecation/encoding warnings into errors, fixes stdout Unicode handling, rejects a known bad MSYS2/MinGW Python combination, handles `--internal regenerate` or helper scripts without full argparse, records the Meson command path, validates duplicate option spelling, and delegates to `CommandLineParser.run()`. `CommandLineParser` lazily imports command modules in `__init__`, registers public and hidden commands, expands response-file arguments, parses, invokes the selected `run_func`, and always shuts down logging. If no command is given or the first token is not recognized, it prepends `setup` and later warns about deprecated implicit setup.

## dependencies

The dispatcher depends on command modules (`mconf`, `mdist`, `minit`, `minstall`, `mcompile`, `mdevenv`, `mformat`, and others), `mlog`, utility exceptions, `argparse`, `platform`, `importlib`, and environment variables such as `MESON_FORCE_BACKTRACE`, `MESON_SHOW_DEPRECATIONS`, and `MESON_RUNNING_IN_PROJECT_TESTS`.

## integration points

Every public Meson CLI command is registered here. Backends call `meson --internal ...` paths through this file. Script helpers are imported from `mesonbuild.scripts`. The Meson executable path set through `mesonlib.set_meson_command()` is used by generated build rules and scripts.

## risks

Import order is performance-sensitive and intentionally minimized before full parsing. Hidden commands use standalone parsers because argparse cannot hide subparsers cleanly. Error handling distinguishes Meson exceptions, `OSError`, runpython, and likely Meson bugs; changing return codes can break scripts. Implicit setup compatibility creates ambiguity and is only warned after command execution.

## test/build signals

Tests should cover subcommand registration, aliases (`format`/`fmt`), hidden `runpython`, implicit setup warning, `--internal` scripts, duplicate option rejection, Unicode stdout reconfiguration, forced traceback behavior, and return codes for MesonException versus unexpected exceptions. Build signals are CLI exit statuses and generated log output.
