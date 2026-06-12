# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/test_data/regex-metadata.json

## Purpose

This file is a checked-in Cargo metadata JSON fixture for rust-analyzer's `project-model` tests. It models the `regex` workspace and dependency graph as Cargo would report it, using `$ROOT$` placeholders in paths so tests can compare normalized, machine-independent metadata.

The fixture contains 32 packages, with `regex 1.7.1 (path+file:///$ROOT$regex)` as the resolve root. It also includes registry dependencies, path workspace members, target declarations, feature maps, resolved feature selections, dependency edges, and workspace-level fields such as `workspace_root`, `workspace_members`, and `target_directory`.

## Important APIs/Data Structures

The top-level object follows Cargo's `cargo metadata` shape:

- `packages`: full package records, including package IDs, manifest paths, dependencies, targets, feature declarations, authorship and registry metadata.
- `resolve`: the resolved dependency graph, with `root` and `nodes`.
- `workspace_members`: the path packages that belong to the regex workspace.
- `workspace_root`: the normalized workspace root path.
- `target_directory`: the normalized Cargo target directory.
- `metadata` and `version`: Cargo metadata payload and schema version markers.

Package entries expose the core structures that project-model parsers need:

- `dependencies`: declared dependency requirements with `name`, `source`, `req`, `kind`, `rename`, `optional`, `uses_default_features`, `features`, `target`, and `registry`.
- `targets`: crate target declarations with `kind`, `crate_types`, `name`, `src_path`, `edition`, and `doc`/`doctest`/`test` booleans.
- `features`: feature declaration maps, including feature-to-feature and feature-to-dependency links such as `aho-corasick`, `memchr`, `serde_derive`, and `jobserver`.
- `id`: Cargo package IDs that disambiguate duplicate package names and versions.

Important modeled packages include workspace members `regex`, `regex-syntax`, `regex-benchmark`, `regex-debug`, and `rure`, plus registry dependencies such as `aho-corasick`, `memchr`, `lazy_static`, `quickcheck`, `rand`, `serde`, `docopt`, `cc`, `libc`, and platform-specific crates.

## Control Flow

The file has no executable control flow, but it defines test input for control flow inside project-model metadata loading:

1. A test reads this JSON fixture as if it were Cargo's metadata output.
2. The project-model layer deserializes top-level workspace data, package records, targets, dependencies, features, and resolve nodes.
3. The loader uses `resolve.root` to identify the root package, then traverses `resolve.nodes` to derive active dependencies and resolved feature sets.
4. Path packages under `$ROOT$regex` are classified as workspace packages, while `registry+https://github.com/rust-lang/crates.io-index` packages are external dependencies.
5. Target metadata is converted into rust-analyzer crate graph entries, including libraries, binaries, benches, tests, examples, custom build scripts, proc macros, and native/static library targets.

The fixture deliberately exercises several non-trivial paths: duplicate package names with different versions (`regex` 1.7.1 path plus `regex` 1.8.1 registry, `regex-syntax` 0.6.28 path plus 0.7.1 registry, `cfg-if` 0.1.10 plus 1.0.0), renamed dependency names in resolve nodes (`regex_syntax`, `proc_macro2`, `cfg_if`), optional dependencies, dev dependencies, build scripts, and platform-specific dependencies.

## Dependencies

This fixture depends conceptually on Cargo's metadata schema and rust-analyzer's project-model deserialization expectations. It is not consumed by Cargo during a normal build; it is consumed by tests as static input.

The modeled dependency graph centers on path package `regex 1.7.1`, which depends on `aho-corasick`, `lazy_static`, `memchr`, `quickcheck`, `rand`, and path package `regex-syntax 0.6.28`. Other workspace packages depend on the same path `regex` and `regex-syntax` packages:

- `regex-benchmark` depends on build/runtime support crates including `cc`, `cfg-if 0.1.10`, `docopt`, `libc`, `memmap`, `pkg-config`, `serde`, `regex`, and `regex-syntax`.
- `regex-debug` depends on `docopt`, `regex`, `regex-syntax`, and `serde`.
- `rure` depends on `libc` and `regex`.

The fixture also models secondary registry graph branches: `serde_derive` through `proc-macro2`, `quote`, and `syn`; `rand` through `rand_core` and `getrandom`; Windows support through `winapi` and architecture-specific import crates; and `docopt` through `regex 1.8.1`, `lazy_static`, `serde`, and `strsim`.

## Integration Points

The main integration point is rust-analyzer's `project-model` test suite. The fixture is useful for testing:

- Cargo metadata JSON parsing.
- Workspace member detection.
- Package ID disambiguation when multiple versions or sources share a package name.
- Conversion of Cargo target kinds into rust-analyzer crate graph nodes.
- Path placeholder normalization with `$ROOT$`.
- Feature resolution from `resolve.nodes`, distinct from declared feature maps in `packages`.
- Handling of build scripts, benches, examples, tests, proc macros, static libraries, and cdylibs.
- Handling of registry, path, dev, optional, and target-specific dependency records.

The fixture's `$ROOT$` paths are an important integration contract: tests can substitute a temporary or repository-specific root without rewriting the semantic metadata.

## Risks

The primary risk is fixture drift. If Cargo changes the metadata schema, rust-analyzer's parser changes expectations, or the regex workspace fixture is regenerated with different crate versions, tests may fail because the checked-in JSON no longer matches expected snapshots or parser assumptions.

Duplicate package names are intentional but fragile. Consumers must key by full Cargo package ID, not just package name, because both `regex` and `regex-syntax` appear in path and registry versions, and both `cfg-if` 0.1.10 and 1.0.0 are present.

The file is large and manually editing it is error-prone. A small mismatch between `packages[].dependencies` and `resolve.nodes[].deps`, a broken `$ROOT$` placeholder, or an invalid target path can mask the behavior the fixture is supposed to test.

Resolved features and declared features have different meanings. Tests that conflate `packages[].features` with `resolve.nodes[].features` could produce incorrect crate configuration.

Platform and build-script metadata can be easy to overlook. The fixture includes `custom-build`, proc-macro, Windows-specific crates, WASI, examples, benches, tests, and multiple target crate types, all of which may affect crate graph construction.

## Test/Build Signals

Because this is a JSON test fixture, the first signal is syntactic validity. `jq` parses the file successfully and reports top-level keys `metadata`, `packages`, `resolve`, `target_directory`, `version`, `workspace_members`, and `workspace_root`.

Structural signals observed from the fixture:

- `packages` contains 32 package records.
- `workspace_members` contains five path members: `regex-benchmark`, `regex`, `regex-syntax`, `rure`, and `regex-debug`.
- `resolve.root` is `regex 1.7.1 (path+file:///$ROOT$regex)`.
- `target_directory` is `$ROOT$regex/target`.
- `version` is `1`.

Useful validation commands for this fixture are:

```sh
jq empty sources/rust/src/tools/rust-analyzer/crates/project-model/test_data/regex-metadata.json
jq '.packages | length' sources/rust/src/tools/rust-analyzer/crates/project-model/test_data/regex-metadata.json
jq '.workspace_members, .resolve.root' sources/rust/src/tools/rust-analyzer/crates/project-model/test_data/regex-metadata.json
```

Project-level validation would come from the rust-analyzer `project-model` tests that load this fixture and compare the resulting workspace or crate graph against expected output.
