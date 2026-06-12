# Research: sources/meson/mesonbuild/utils/core.py

## Purpose
Provides minimal core utility classes needed by Meson scripts without importing the full Meson stack, especially exceptions, environment transformations, and executable serialization.

## Important APIs/Data Structures
`MesonException` carries optional file/line/column context and has `from_node()`. `MesonBugException` appends a bug-report message. `HoldableObject` prevents direct instantiation. `EnvironmentVariables` records set/append/prepend/unset operations and applies them with `get_env()`. `ExecutableSerialisation` is a dataclass describing a command, env, wrapper, cwd, capture/feed paths, install metadata, and execution flags.

## Control Flow
`EnvironmentVariables` stores operations in order and applies them to a copied environment. It enforces conflicts between setting and unsetting variables. `ExecutableSerialisation.__post_init__()` initializes runtime-only fields such as `pickled`, `skip_if_destdir`, `subproject`, and `dry_run`.

## Dependencies
Uses standard `dataclasses`, `os`, and typing. Type-only imports refer to parser nodes, programs, and subproject types to avoid runtime cycles.

## Integration Points
`meson_exe.py`, gettext helpers, custom target execution, and interpreter object holders rely on these low-level definitions.

## Risks
Environment operation ordering and unset semantics are observable. The append/prepend helper names are from the perspective of provided values and must remain compatible with existing behavior. Serialization objects are pickled across Meson invocations, so field changes need migration awareness.

## Test/Build Signals
Tests should cover env merging, hashing, set/unset conflicts, default formatting, pickled executable objects, and exception location formatting.
