# Research: sources/meson/mesonbuild/scripts/clangtidy.py

## Purpose

This file implements Meson's helper for running `clang-tidy` on source files and optionally applying fix-its with `clang-apply-replacements`. It integrates with Meson's build directory and compilation database through shared clang-tool runner helpers.

## Important APIs/Data Structures

- `run_clang_tidy(fname, tidyexe, builddir, fixesdir)` is the async per-source worker.
- `run(args)` parses `--fix`, `--color`, `sourcedir`, and `builddir`; detects clang-tidy and optionally clang-apply-replacements; creates a fixes directory; runs the source walker; and applies replacements.
- The worker creates one temporary YAML fixes file per source when fix mode is enabled.

## Control Flow

`run()` resolves source and build directories, detects `clang-tidy`, appends `--use-color` when requested and appropriate, and if `--fix` is set detects `clang-apply-replacements`. It clears or removes any previous `meson-private/clang-tidy-fix` path and recreates it.

`run_clang_tidy()` optionally creates an export-fixes YAML path in that directory, then invokes clang-tidy with `-quiet`, `-p <builddir>`, and the source filename through buffered output. After all sources are processed, `run()` applies replacements with formatting and conflict-ignore flags. Nonzero tidy or apply return codes are reported to stderr and returned.

## Dependencies

The file depends on `argparse`, `subprocess`, `Path`, `tempfile`, `os`, `shutil`, `sys`, typing, `.run_tool` helpers, and tool detection functions `detect_clangtidy()` and `detect_clangapply()`.

## Integration Points

This script is an internal Meson clang-tidy entry point. It consumes the build directory's compilation database via `-p`, enumerates sources with `run_clang_tool_on_sources()`, and stores fix files in Meson's private build directory before invoking clang-apply-replacements.

## Risks

- Fix mode deletes any existing `meson-private/clang-tidy-fix` directory or file.
- Temporary fixes files are created even if clang-tidy later fails for that source.
- Command construction assumes clang-tidy accepts `--use-color`, `-quiet`, `-p`, and `-export-fixes` in the detected version.
- Applying replacements after a partially failing run is avoided only because the function returns tidy errors before apply errors; replacement execution itself still occurs before that check.

## Test/Build Signals

Useful signals include runs with and without `--fix`, missing clang-tidy and missing clang-apply-replacements detection, color modes, projects with valid compilation databases, tidy failures, replacement failures, and verification that fix YAML files are created under `meson-private/clang-tidy-fix` and applied to source files.
