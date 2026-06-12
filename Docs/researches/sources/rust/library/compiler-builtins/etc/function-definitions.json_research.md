# Research: sources/rust/library/compiler-builtins/etc/function-definitions.json

## Purpose

This generated JSON file maps public libm function names to implementation source files and type categories.

## Important APIs/Data Structures

The top-level object contains `__comment` plus one key per function. Each function entry has `sources`, a list of relative source paths, and `type`, such as `f32`, `f64`, `f16`, or `f128`.

## Control Flow

The Python updater regenerates the file from rustdoc JSON and source scanning. Consumers can inspect it to determine which tests may need rerunning when implementation files change.

## Dependencies

Dependencies are the public libm API, rustdoc JSON output, and `etc/update-api-list.py` generation logic.

## Integration Points

It integrates with maintenance workflows around API coverage and change impact analysis for libm functions.

## Risks

Because it is checked in generated data, manual edits can drift from actual sources. Rustdoc or source-layout changes can also make generated mappings incomplete.

## Test/Build Signals

The update script's `--check` mode is the primary signal; diffs indicate the file is stale.
