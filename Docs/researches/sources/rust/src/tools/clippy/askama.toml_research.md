# Research: sources/rust/src/tools/clippy/askama.toml

## Purpose

This file configures Askama template loading for Clippy documentation/page generation. It points Askama at `util/gh-pages/` and suppresses template whitespace.

## Important APIs and Data Structures

The `[general]` table contains `dirs = ["util/gh-pages/"]` and `whitespace = "suppress"`. These are consumed by the `askama` crate at compile time for template discovery and rendering behavior.

## Control Flow

When tests or tools compile Askama templates, the crate reads this configuration, searches the configured directory, and applies whitespace suppression to rendered templates.

## Dependencies

It depends on Askama's configuration schema and the presence of templates under `util/gh-pages`.

## Integration Points

The config supports Clippy's generated documentation pages and metadata collection tooling that use Askama templates from the gh-pages utility directory.

## Risks

Moving templates without updating this file breaks template compilation. Whitespace suppression can affect generated HTML diffs and must match expected output baselines.

## Test and Build Signals

Signals include successful compilation of Askama-using tests/tools and stable generated documentation output.
