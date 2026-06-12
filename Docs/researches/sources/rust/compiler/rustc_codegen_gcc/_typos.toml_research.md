# Research: sources/rust/compiler/rustc_codegen_gcc/_typos.toml

## Purpose
This file configures the `typos` spell checker for project-specific terms and generated exclusions.

## Important APIs/Data Structures
It extends accepted words with `ba`, `hsa`, `olt`, `seh`, and `typ`, and excludes `src/intrinsic/archs.rs` and `src/intrinsic/old_archs.rs`.

## Control Flow
There is no runtime control flow. The `typos` tool reads the TOML and applies these dictionary and file filters.

## Dependencies
It depends on crate-ci `typos` and its configuration schema.

## Integration Points
The main CI `spell_check` job runs typos and uses this file to avoid false positives.

## Risks
Over-broad accepted words can hide real typos. Excluded generated files will not be checked for accidental hand-written text errors.

## Test/Build Signals
The `crate-ci/typos` GitHub Action and local `typos` run are the relevant signals.
