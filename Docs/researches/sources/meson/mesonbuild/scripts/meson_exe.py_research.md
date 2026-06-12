# Research: sources/meson/mesonbuild/scripts/meson_exe.py

## Purpose
Runs Meson-serialized executables or direct command lines with Meson-managed environment, wrappers, input feeding, and output capture.

## Important APIs/Data Structures
`buildparser()` defines `--unpickle`, `--capture`, and `--feed`. `run_exe(exe, extra_env=None)` executes an `ExecutableSerialisation` object. `run(args)` either unpickles a serialized executable or constructs a new one from command arguments.

## Control Flow
`run_exe()` prepends an executable wrapper when present, merges environment modifications and extra PATHs, handles Wine `WINEPATH`, opens feed input, runs the process, prints diagnostics on failure, and writes captured stdout only when content changed.

## Dependencies
Uses `ExecutableSerialisation` from `utils.core`, `subprocess`, `pickle`, and locale decoding. Wine path support imports `mesonlib` lazily.

## Integration Points
This is a central Meson internal wrapper for generated tests, custom targets, gettext updates, and cross-execution through exe wrappers.

## Risks
Incorrect serialized data can affect cwd, env, wrappers, and capture behavior. Verbose mode cannot combine with capture. Windows `STATUS_DLL_NOT_FOUND` is specially translated into `FileNotFoundError`, so callers may depend on that diagnostic.

## Test/Build Signals
Signals include child return code propagation, stable capture files, stderr warning passthrough on success, and useful stdout/stderr dumps on failure. Tests should cover pickled and direct modes, feed input, env merging, and wrapper command composition.
