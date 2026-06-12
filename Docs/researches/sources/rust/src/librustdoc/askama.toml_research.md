# Research: sources/rust/src/librustdoc/askama.toml

## Purpose
This file configures Askama templates used by rustdoc. It points template discovery at rustdoc's HTML template directory and controls whitespace rendering.

## Important APIs/data structures
The `[general]` table sets `dirs = ["html/templates"]` and `whitespace = "suppress"`. These are Askama configuration keys consumed at macro expansion/build time.

## Control flow
When Askama derives or compiles templates in the rustdoc crate, it loads this config, searches `html/templates`, and suppresses template whitespace according to Askama's rules.

## Dependencies
It depends on the `askama` dependency declared in `Cargo.toml` with config/derive support, and on the `html/templates` directory existing relative to the crate.

## Integration points
This config connects rustdoc's HTML renderer templates to Askama. It indirectly affects generated HTML formatting and any tests that compare rendered output.

## Risks
Changing whitespace policy can produce broad snapshot or UI-test churn. Moving template directories without updating this config will break template resolution.

## Test/build signals
The primary signal is successful compilation of rustdoc template derives. Rendered HTML tests or UI snapshots can detect whitespace behavior changes.
