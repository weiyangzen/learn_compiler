# Research: sources/rust/src/ci/citool/src/utils.rs

## Purpose

This module provides small shared citool helpers for environment loading, file reading, pluralization, collapsible Markdown/details output, path normalization, and lazy submodule initialization.

## Important APIs and Data Structures

Public APIs are `load_env_var`, `read_to_string`, `pluralize`, `output_details`, `normalize_path_delimiters`, and `init_submodule_if_needed`.

## Control Flow

Helpers add `anyhow` context to environment/file errors, format plural suffixes, emit `<details><summary>...</summary>` blocks around deferred output, convert Windows path separators to `/`, and run `git submodule update --init -- <path>` if a submodule path does not exist.

## Dependencies

It depends on `std::env`, `std::fs`, `std::process::Command`, `Cow`, `Path`, `anyhow`, and the external `git` executable for submodule initialization.

## Integration Points

All citool modules use these helpers for consistent diagnostics and output formatting. Local job execution relies on `init_submodule_if_needed` before Docker runs.

## Risks

The details helper prints raw HTML/Markdown and assumes GitHub-compatible rendering. Submodule initialization has side effects in the checkout and can fail if git is unavailable. Path normalization is delimiter-only and does not canonicalize paths.

## Test and Build Signals

Signals are clear error contexts for missing env/files, correctly folded report sections, normalized test names across platforms, and local job execution initializing `src/llvm-project` when absent.
