# Research: sources/rust-clippy/askama.toml

## Purpose
This file configures Askama template lookup and whitespace handling for Clippy utility pages.

## Important APIs/data structures
It sets `dirs = ["util/gh-pages/"]` and `whitespace = "suppress"` under `[general]`.

## Control flow
Askama reads the TOML during template compilation and uses the configured directory and whitespace policy.

## Dependencies
It depends on Askama's configuration schema and templates existing under `util/gh-pages`.

## Integration points
The top-level manifest uses Askama as a dev dependency for generated pages and documentation utilities.

## Risks
Moving templates without updating this file breaks template compilation. Whitespace policy changes can alter generated HTML diffs.

## Test/build signals
Signals are successful builds/tests of utilities that compile Askama templates.
