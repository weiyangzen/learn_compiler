# Research: sources/meson/mesonbuild/_pathlib.py

## Purpose
Meson-specific shim around Python `pathlib` that works around a Windows `Path.resolve()` bug while behaving like normal `pathlib` elsewhere.

## Important APIs/Data Structures
Exports `PurePath`, `PurePosixPath`, `PureWindowsPath`, and `Path`; on non-Windows it also exports `PosixPath` and `WindowsPath`. On Windows it defines a private `_Path` subclass/derived class whose `resolve(strict=False)` catches `OSError` and returns a normalized path instead.

## Control Flow
At import time it aliases pure path classes from `pathlib`, checks `platform.system().lower()`, selects a base class compatible with Python versions before and after 3.12, and conditionally replaces `Path`. Non-Windows imports are pass-through.

## Dependencies
Depends on Python `pathlib`, `os.path.normpath`, `platform`, and `sys.version_info`.

## Integration Points
The module is intended to be injected into `sys.modules['pathlib']` by Meson startup code, so normal `import pathlib` inside Meson can receive the patched behavior on affected Windows systems.

## Risks
Risks include diverging from upstream `pathlib`, incomplete export parity on Windows, type-checking ambiguity from dynamic `Path` assignment, and masking real `resolve` errors by normalizing paths.

## Test/Build Signals
Signals include Windows path-resolution tests involving inaccessible or unusual paths, and non-Windows tests confirming normal `pathlib.Path` identity and behavior.
