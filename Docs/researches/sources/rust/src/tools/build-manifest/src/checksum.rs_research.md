# Research: sources/rust/src/tools/build-manifest/src/checksum.rs

## Purpose
This module computes and caches SHA-256 checksums for package files referenced by distribution manifests.

## Important APIs/Data Structures
`Checksums` stores a map from package names to paths and a mutex-protected cache from path to computed hash. It uses `Manifest` and `FileHash` from `crate::manifest`. The private `hash` helper streams a file through `Sha256`.

## Control Flow
`Checksums::new` walks manifest packages and records file paths that need checksums, asserting that duplicate package names do not map to different paths. Checksum population uses Rayon parallel iteration over requested packages, computes missing hashes, and stores them in the shared cache. `hash` opens a file, wraps it in `BufReader`, feeds it into SHA-256, and returns a hex string.

## Dependencies
The file depends on standard collections, file I/O, paths, mutexes, timing, Rayon parallel iterators, `sha2`, and manifest data types.

## Integration Points
The build-manifest tool uses this module to fill manifest file hash metadata while avoiding repeated hashing of the same path.

## Risks
The shared cache is mutex-protected during parallel work; contention is possible but bounded by file hashing cost. Duplicate package-path assertions can fail on inconsistent manifest inputs. Filesystem errors propagate through boxed errors.

## Test/Build Signals
No local unit tests are present. Build coverage checks API consistency; integration behavior depends on build-manifest tests or distribution tooling runs.
