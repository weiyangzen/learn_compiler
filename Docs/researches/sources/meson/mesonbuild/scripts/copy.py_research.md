# Research: sources/meson/mesonbuild/scripts/copy.py

## Purpose

This file provides a tiny build-time copy helper. It exists so Meson can copy files portably through Python rather than selecting platform-specific shell commands such as `cp` or `copy`.

## Important APIs/Data Structures

- `run(args)` copies `args[0]` to `args[1]` with `shutil.copy2()`.
- It returns `0` on success and `1` on any exception.
- `copy2()` preserves metadata where supported.

## Control Flow

The function tries to copy the source path to the destination path. Any exception, including missing arguments, missing source, permission errors, or destination failures, is caught and converted to status `1`.

## Dependencies

The file depends on `shutil` and typing.

## Integration Points

Backends or generated Meson helper commands can call this script for portable file copies during builds. It is a minimal internal command that likely appears in generated custom command rules.

## Risks

- All exceptions are swallowed, so callers only receive a generic failure status with no diagnostic.
- There is no argument-count validation, directory creation, or explicit overwrite policy beyond `copy2()` behavior.
- Metadata preservation may vary by platform and filesystem.

## Test/Build Signals

Useful signals include copying an existing file, overwriting an existing destination, preserving timestamps/metadata where expected, failure for missing source or missing destination directory, and generated backend rules that use the helper during an actual build.
