# Research: sources/rust/src/tools/tidy/src/triagebot.rs

## Purpose

`triagebot.rs` validates paths referenced by `triagebot.toml`, catching broken mention filters, owner assignment paths, and autolabel trigger files.

## Important APIs and Data Structures

The public API is `check(path, tidy_ctx)`. `SUBMODULES` is a lazy list derived from `crate::deps::WORKSPACES`. Helpers `is_not_in_submodule` and `is_in_submodule` handle triagebot's inability to match inside submodules. The TOML document is parsed into `toml::Value`.

## Control Flow

If `triagebot.toml` is absent, the check returns for tarball compatibility. It parses `[mentions]`, accepting direct existing paths but rejecting paths inside submodules; missing mention paths are compiled as glob patterns and checked by walking the repository outside submodules. It then validates `[assign.owners]` path keys and `[autolabel.*].trigger_files` entries for existence.

## Dependencies

The module depends on `toml`, `globset`, `ignore::WalkBuilder`, `LazyLock`, `HashSet`, and workspace submodule metadata from `deps`.

## Integration Points

`main.rs` runs this against the repository root. It connects repository path changes to triagebot automation configuration.

## Risks

The check unwraps TOML parsing and glob construction, so malformed configuration can panic. Submodule handling depends on workspace metadata being complete enough for triagebot's path limitations. Glob validation walks the repository and can be sensitive to ignore behavior.

## Test and Build Signals

`x test tidy` reports broken `[mentions.*]`, `[assign.owners]`, and autolabel `trigger_files` paths. Absence of `triagebot.toml` is a skip, not an error.
