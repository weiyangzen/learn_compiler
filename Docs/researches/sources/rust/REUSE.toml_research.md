# Research: sources/rust/REUSE.toml

## Purpose
`REUSE.toml` configures how `reuse-tool` assigns copyright and SPDX license metadata across the Rust source tree. Its main role is to avoid requiring per-file notices for broad Rust-owned subtrees while still preserving explicit overrides for imported or specially licensed code.

## Important APIs/Data Structures
The file is TOML data, not executable code. The primary data structure is repeated `[[annotations]]` tables. Each annotation provides a `path` or path array, `precedence = "override"`, `SPDX-FileCopyrightText`, and `SPDX-License-Identifier`.

## Control Flow
The effective flow is matching by annotation path. The broad first annotation applies `MIT OR Apache-2.0` to major Rust-owned directories and top-level project files, while later annotations override narrower imported assets such as LLVM wrapper code, Unicode data, fonts, `normalize.css`, documentation bundles, `backtrace`, `src/llvm-project`, and `src/gcc`.

## Dependencies
The comments name `reuse-tool` version `4.0.3` and point to the REUSE specification. The paths cover compiler, library, tests, docs, GitHub metadata, package manager files, and vendored source directories.

## Integration Points
This file integrates with license compliance tooling and any Rust repository checks that depend on SPDX metadata. It is also connected to bootstrap configuration through `bootstrap.example.toml`, which exposes a `build.reuse` executable path and notes when REUSE output must be regenerated.

## Risks
The broad override annotation can mask missing per-file notices if a path should have a non-Rust license. Conversely, missing a new imported subtree can cause compliance failures or incorrect metadata. Path globs for third-party assets need careful maintenance because this file intentionally centralizes license attribution.

## Test/Build Signals
The file is validated by REUSE tooling rather than compiled. A relevant signal is whether `reuse-tool` accepts the annotations and whether repository license checks detect changed overall licensing. Comments state that cached REUSE output usually avoids requiring the executable unless licensing changes.
