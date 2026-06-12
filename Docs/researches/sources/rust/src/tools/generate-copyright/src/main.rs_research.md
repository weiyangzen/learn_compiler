# Research: sources/rust/src/tools/generate-copyright/src/main.rs

## Purpose

Coordinates copyright manifest generation from bootstrap-provided environment variables, Cargo dependency metadata, and in-tree license metadata JSON.

## Important APIs/Data Structures

`CopyrightTemplate` and `LibraryCopyrightTemplate` are Askama templates. `Metadata`, `Node`, and `License` mirror bootstrap JSON. `Node::trim_clone` filters the metadata tree to the library subset. `env_string` and `env_path` validate required inputs.

## Control Flow

The program reads paths and manifest lists from environment variables, collects Cargo metadata for all manifests and library manifests, annotates dependencies that are in libstd, deserializes tree metadata, trims the tree to `library/`, renders the full and library templates, normalizes CRLF, and writes destination files.

## Dependencies

Depends on `anyhow`, `askama`, `serde_json`, filesystem APIs, and the local `cargo_metadata` module.

## Integration Points

Designed for bootstrap rather than ad hoc use. Inputs come from environment variables such as `CARGO_HOME`, `DEST`, `DEST_LIBSTD`, `SRC_DIR`, `VENDOR_DIR`, `CARGO`, `LICENSE_METADATA`, and `CARGO_MANIFESTS`.

## Risks

Path assumptions are strict: manifests must be under `SRC_DIR`, library manifests are detected by stripped paths starting with `library`, and `trim_clone` unwraps the library tree. Template changes can break generation at compile or render time.

## Test/Build Signals

Signals include `x.py run generate-copyright`, successful Askama rendering, and generated full/libstd copyright files with normalized newlines.
