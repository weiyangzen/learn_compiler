# Research: sources/rust/src/tools/generate-copyright/src/cargo_metadata.rs

## Purpose

Collects out-of-tree Cargo dependency license metadata and notice/license file contents for copyright generation.

## Important APIs/Data Structures

`Error` models I/O, cargo metadata, and path scraping failures. `Package` keys dependencies by name and version. `PackageMetadata` stores license, authors, notices, and optional libstd membership.

## Control Flow

`get_metadata_and_notices` first gathers metadata for each manifest and then scrapes important files from the vendor directory. `get_metadata` ignores in-tree packages outside cargo home. `load_important_files` scans package vendor directories for copyright, licence, license, author, or notice files and reads files or one-level nested files.

## Dependencies

Depends on `cargo_metadata`, filesystem APIs, `BTreeMap`, and path comparison against cargo home, vendor root, and Rust source root.

## Integration Points

Called by `generate-copyright` main for all manifests and the library subset. Its output feeds Askama templates as dependency tables and notice bodies.

## Risks

Vendor directory names must be `name-version`. Missing vendor directories or non-UTF-8/large notice files can fail generation. The important-file heuristic may include too much or miss unusual license filenames.

## Test/Build Signals

Signals include cargo metadata command success, printed scraping progress, and generated dependency sections containing license/authors/notices.
