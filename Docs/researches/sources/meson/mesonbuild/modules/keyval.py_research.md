# Research: sources/meson/mesonbuild/modules/keyval.py

## Purpose
This module implements Meson's `keyval` extension module. It loads a simple key/value configuration file during configure and returns a Python dictionary to the Meson interpreter.

## Important APIs/Data Structures
`KeyvalModule` exposes `load()`. `_load_file()` parses files into `Dict[str, str]`. Accepted input is a source path string or `mesonlib.File`; no kwargs are allowed.

## Control Flow
`load()` resolves the input to an absolute path. Built files are resolved with the file object's source/build path logic; plain strings are resolved relative to the source root. Non-built files are added to `interpreter.build_def_files` so Meson knows reconfiguration depends on them. `_load_file()` reads UTF-8 text, strips comments after `#`, trims whitespace, ignores lines without `=`, splits on the first `=`, and stores stripped key/value strings.

## Dependencies
The module depends only on Meson `mesonlib`, the interpreter's source/build roots, and typed/no-kwarg decorators. It uses Python `os.path` for path construction.

## Integration Points
The parsed dictionary is returned directly to Meson DSL code. By adding source files to `build_def_files`, the module integrates with Meson's configure regeneration tracking.

## Risks
The parser is intentionally minimal: it has no escaping, quoting, sections, duplicate detection, multiline values, or way to preserve `#` inside values. Later duplicate keys overwrite earlier values silently. Built files are not added to `build_def_files`, so callers must ensure build-time generation ordering is otherwise valid.

## Test/Build Signals
Tests should check comment stripping, whitespace trimming, ignored malformed lines, first-`=` splitting, duplicate-key overwrite behavior, file-not-found error messages, and reconfigure tracking for source files.
