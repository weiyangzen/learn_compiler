# Research: sources/meson/mesonbuild/modules/python3.py

## Purpose
This deprecated module implements the older `python3` Meson extension module. It offers basic Python 3 extension-module creation, interpreter discovery, language version reporting, and sysconfig path lookup.

## Important APIs/Data Structures
`Python3Module` exposes `extension_module`, `find_python`, `language_version`, and `sysconfig_path`. `_MOD_KWARGS` reuses shared-module kwargs except `name_prefix` and `name_suffix`, which the module controls. The module metadata marks it deprecated since Meson 0.48.0.

## Control Flow
`extension_module()` chooses platform-specific suffixes (`so` on Darwin, `pyd` on Windows, default elsewhere), clears `name_prefix`, and delegates to `interpreter.build_target()` with `SharedModule`. `find_python()` uses a machine-file `python3` binary entry when present, otherwise creates an `ExternalProgram` for `python3` using Meson's Python command. `language_version()` returns the current interpreter's sysconfig Python version. `sysconfig_path()` validates the requested path name and returns a prefix-stripped sysconfig path.

## Dependencies
The module depends on Meson build target/source classes, shared-module kwargs, `ExternalProgram`, `mesonlib`, and Python `sysconfig`.

## Integration Points
The outputs are standard Meson shared modules and external program objects. This module is retained for compatibility, while new projects are expected to use `sources/meson/mesonbuild/modules/python.py`.

## Risks
It reports paths and language version from the Python running Meson, not necessarily the Python executable returned by `find_python()`. It lacks modern dependency, install-dir, limited API, and bytecompile support. Platform suffix logic is simplistic compared with the modern module's ABI-derived suffix handling.

## Test/Build Signals
Tests should verify deprecation status, suffix selection per platform, `name_prefix` clearing, machine-file binary lookup, invalid sysconfig path errors, and successful `SharedModule` target creation.
