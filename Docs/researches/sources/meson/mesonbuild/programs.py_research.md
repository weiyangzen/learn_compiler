# Research: sources/meson/mesonbuild/programs.py

## Purpose

This file provides Meson's representation and lookup logic for executable programs. It defines an abstract `Program` interface, concrete `ExternalProgram` discovery/version behavior, a non-existing sentinel, and a generator helper for finding tools from machine files, environment entries, and default names.

## Important APIs/Data Structures

- `Program` defines the interface: `found()`, `get_version()`, `get_command()`, `get_path()`, `get_name()`, `runnable()`, and `description()`.
- `ExternalProgram` searches for or wraps a command list, normalizes Windows executable/script behavior, resolves shebang interpreters, records `path`, and caches version detection.
- `ExternalProgram.from_bin_list()` looks up a binary entry in an environment for a machine.
- `ExternalProgram.from_entry()` builds an `ExternalProgram` from a machine-file or environment command entry.
- `NonExistingExternalProgram` is a sentinel whose command is `[None]` and `found()` is always false.
- `find_external_program()` yields candidate `ExternalProgram` objects from cross/native file entries first and hard-coded defaults second.

## Control Flow

Constructing `ExternalProgram` with a command list skips normal PATH search but may rewrite scripts through `_shebang_to_cmd()` on Windows. Without a command, `_search()` checks explicit search directories, avoids PATH lookup for relative names containing a directory component, calls `shutil.which()`, applies OS/2 fallback extensions, and delegates Windows quirks to `_search_windows_special_cases()`.

Windows search handles PATHEXT ambiguity, absolute paths without extensions, interpreted scripts with shebangs, `WindowsApps` path sanitization, and lower-casing executable extensions. Unix-like search mostly trusts `shutil.which()` and executable bits, with shebang handling for non-executable scripts in explicit search directories.

`get_version()` runs `<command> --version` either directly with `Popen_safe()` or through an interpreter's `run_command_impl()`, then extracts the first version-looking number and caches it.

## Dependencies

The file depends on `mesonlib` for platform detection, Python command substitution, subprocess helpers, exceptions, ordered sets, and abstract base support; `mlog` for user/debug logging; `MachineChoice`; and standard `os`, `shutil`, `stat`, `sys`, `re`, `functools`, `Path`, and `abc`.

## Integration Points

External program objects are used by interpreters, compilers, tool detection, test wrappers, cross/native machine files, and custom commands. `find_external_program()` is the common pattern for tools that may be configured in cross files but can fall back to defaults for native or allowed cross contexts.

## Risks

- Windows script and executable resolution has many compatibility branches and can run the wrong interpreter if shebang parsing changes.
- `get_version()` assumes version output contains numeric dotted strings.
- `from_entry()` intentionally does no search for command lists, so invalid configured lists fail differently from plain names.
- Excluding paths and sanitizing `WindowsApps` affects reproducibility and Store-installed Python behavior.
- The static `Program.for_machine` differs conceptually from the machine argument passed to binary lookup.

## Test/Build Signals

Useful signals include discovery tests for absolute paths, PATH lookup, search directories, excluded paths, missing programs, command-list entries, shebang scripts, non-executable scripts, Windows extension handling, OS/2 extension fallback, `WindowsApps` sanitization, configured cross/native binary entries, and version extraction through both direct subprocess and interpreter-mediated execution.
