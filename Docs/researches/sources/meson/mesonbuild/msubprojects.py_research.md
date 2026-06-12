# Research: sources/meson/mesonbuild/msubprojects.py

## Purpose

This file implements Meson's `subprojects` command family. It manages wrap-based subprojects by updating, checking out, downloading, iterating commands, purging artifacts, updating WrapDB metadata, and saving or applying packagefiles overlays.

## Important APIs/Data Structures

- `read_archive_files()`: lists files inside zip or tar source archives for packagefiles diffing.
- `Logger`: thread-safe progress and log flushing helper for parallel subproject tasks.
- `Runner`: per-wrap task executor with methods for WrapDB update, file/git/hg/svn update, checkout, download, foreach, purge, and packagefiles handling.
- CLI helpers: `add_common_arguments()`, `add_subprojects_argument()`, `add_wrap_update_parser()`, and `add_arguments()`.
- `run()`: command entry point that discovers subprojects, filters wraps, schedules parallel runners, and returns the failure count.

## Control Flow

`run()` validates the source directory, uses `IntrospectionInterpreter` to find the subproject directory, constructs a wrap `Resolver`, filters wraps by name patterns and type filters, runs any command-specific pre-hook, and dispatches each wrap to a `Runner` through a `ThreadPoolExecutor` attached to a new asyncio loop. It flushes progress output, runs any post-hook, warns about failures, and returns the number of failed subproject tasks.

`Runner.__post_init__()` copies the resolver because resolution is stateful and not thread-safe, then binds the selected command method from parsed options. `Runner.run()` records progress, catches `MesonException`, queues logs, and reports completion through `Logger`.

Update flows dispatch by wrap type. Git update is the most complex: it validates repository state and origin URL, optionally resets origin URLs, determines current branch/detached state, fetches only the requested revision, then chooses checkout/reset/rebase behavior based on `--reset`, current branch, and upstream relation. File wraps require `--reset` to delete and redownload. Hg and SVN use their command-line tools. Successful updates refresh the wrap hash cache.

Other commands are narrower: `download()` resolves missing subprojects, `checkout()` checks out or creates git branches, `foreach()` runs a user command in downloaded subprojects, `purge()` optionally deletes redirected wrap files, cached archives, and subproject directories, and `packagefiles()` applies patch overlays or saves files not present in the original archive.

## Dependencies

The module depends on Meson's wrap resolver and WrapDB helpers, `IntrospectionInterpreter`, logging, git helpers, process helpers, and Windows-safe removal. Standard dependencies include `argparse`, `asyncio`, `ThreadPoolExecutor`, `fnmatch`, `tarfile`, `zipfile`, `subprocess`, `shutil`, and `Path`.

## Integration Points

This command integrates with the `subprojects/` wrap ecosystem, WrapDB release metadata, package cache, wrap hash cache, VCS command-line tools, Meson's root `meson.build` introspection for custom subproject directory names, and user-facing CLI subcommands.

## Risks

Several operations are intentionally destructive when confirmed or reset, especially git hard reset, file-wrap redownload, purge, and packagefiles save. Git logic must preserve local changes through stashing while still handling detached heads, force-pushed branches, changed wrap revisions, and origin URL changes. Parallel execution means logging and cache/directory deletion need synchronization or defensive error handling. `packagefiles --save` removes and recreates the patch directory based on archive comparison, so archive layout assumptions are important.

## Test/Build Signals

Signals include CLI tests for each subcommand, wrap filtering by pattern and type, parallel progress behavior, WrapDB update cases, git update branch/detached/reset/rebase paths, file wrap reset behavior, purge dry-run versus confirm, cache removal, packagefiles apply/save, and failure aggregation returning the correct nonzero count.
