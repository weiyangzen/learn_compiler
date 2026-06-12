# Research: sources/meson/mesonbuild/wrap/wraptool.py

## Purpose
This module implements the `meson wrap` frontend commands for interacting with WrapDB and local subprojects: listing, searching, installing, showing info/status, promoting nested subprojects, updating WrapDB metadata, and delegating update operations.

## Important APIs/Data Structures
`add_arguments()` installs subcommands into an argparse parser. Command handlers are `list_projects()`, `search()`, `install()`, `info()`, `promote()`, `status()`, `update_db()`, and `run()`. Utility helpers include `get_latest_version()`, `get_current_version()`, and `do_promotion()`. It uses WrapDB helpers `open_wrapdburl`, `read_and_decompress`, `get_releases`, `get_releases_data`, and `parse_patch_url`.

## Control Flow
`add_arguments()` creates subparsers and binds each to `options.wrap_func`. `run()` invokes that function. Online commands read WrapDB release JSON, then print or download data. `install()` verifies the local subproject directory, checks for existing directory/wrap conflicts, downloads the latest `.wrap`, and writes it. `get_current_version()` parses local wrap files and extracts branch/revision from `patch_url` or source filename. `status()` compares local and latest versions for every local `.wrap`. `promote()` finds nested subproject directories/wrap files, checks ambiguity, and copies the selected item into the top-level subproject directory.

## Dependencies
Dependencies include `sys`, `os`, `configparser`, `shutil`, `glob`, Meson's `mesonlib`, `msubprojects`, and wrap network/parsing helpers. It depends on an existing Meson project root for `get_subproject_dir()` and on network access for WrapDB commands unless cached metadata is being handled locally.

## Integration Points
This is the CLI surface over `wrap.py` and `msubprojects`. It writes into the configured `subprojects` directory, consumes `.wrap` files, uses `wrapdb.json` for local WrapDB snapshots, and interacts with shell completions as noted in the source comments.

## Risks
Network commands depend on current WrapDB availability and TLS behavior inherited from `wrap.py`. `install()` will not overwrite existing wrap files or directories, which is safe but can block scripted updates. `get_current_version()` assumes WrapDB-style `[wrap-file]` structure and may reject custom wraps. Promotion can copy full directories and intentionally refuses to overwrite the destination. Ambiguous nested subproject names produce a hard exit requiring user disambiguation.

## Test/Build Signals
Signals include CLI tests for `meson wrap list/search/install/info/status/promote/update-db`, parser completion coverage when arguments change, and integration tests that validate downloaded wraps can later be resolved by `Resolver`.
