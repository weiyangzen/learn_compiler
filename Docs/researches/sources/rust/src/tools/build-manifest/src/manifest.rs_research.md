# Research: sources/rust/src/tools/build-manifest/src/manifest.rs

## Purpose

`manifest.rs` defines the serializable manifest model used by `build-manifest`. It also records which artifact files exist on disk and defers SHA-256 serialization until checksum population has replaced placeholder hash values.

## Important APIs and Data Structures

The main structures are `Manifest`, `Package`, `Target`, `Artifact`, `ArtifactFile`, `Component`, `Rename`, and `FileHash`. `Manifest::add_artifact`, `Artifact::add_file`, `Artifact::add_tarball`, `Target::from_compressed_tar`, `Component::from_pkg`, and `visit_file_hashes` are the important construction and traversal APIs.

## Control Flow

Callers build a `Manifest`, add packages and artifacts, and create `Target` values by probing for `.gz` and `.xz` tarball variants. Existing files are recorded in `Builder.shipped_files`, URLs are derived through `Builder::url`, and missing hashes are represented as `FileHash::Missing` until the checksum module fills them.

## Dependencies

The file depends on `serde` for TOML serialization, `BTreeMap` for deterministic ordering, `PathBuf` for local artifact references, the top-level `Builder`, and `PkgType` for component name conversion.

## Integration Points

`main.rs` uses these types as the release manifest schema. The checksum module traverses hashes through `visit_file_hashes`, and rustup-facing component lists are represented by `Target.components` and `Target.extensions`.

## Risks

`FileHash::Missing` intentionally fails serialization, so every present artifact hash must be resolved before `toml::to_string`. File existence checks determine both manifest availability and shipped-file auditing; wrong input paths silently become unavailable targets.

## Test and Build Signals

Signals include deterministic TOML order, no serialization of missing hashes, expected `.gz`/`.xz` URL pairs for present artifacts, unavailable targets for absent artifacts, and complete shipped-file lists matching generated manifests.
