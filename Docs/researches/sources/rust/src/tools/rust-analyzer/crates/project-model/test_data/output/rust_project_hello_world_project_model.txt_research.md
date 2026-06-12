# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/test_data/output/rust_project_hello_world_project_model.txt

## Purpose

`rust_project_hello_world_project_model.txt` is the baseline expected crate graph rendering for the minimal `hello-world-project.json` fixture. It verifies the simplest rust-project json lowering path.

## Important APIs and Data Structures

- The output contains one `CrateBuilder` entry.
- The crate root is file id 1, edition 2018, display/canonical name `hello_world`, and local origin.
- The crate has no dependencies, no version, no crate attrs, and is not a proc macro.
- `cfg_options` contains `rust_analyzer`, `test`, and `true`.
- `ws_data.target` records the fixture's absent target data as `test has no target data`.

## Control Flow

The corresponding json fixture is parsed, the root module is loaded, and `project_json_to_crate_graph` adds a single local crate. Because the crate is a workspace member and test cfg is enabled in the test setup, the graph includes both rust-analyzer and test cfg atoms.

## Dependencies

This output depends on `hello-world-project.json`, root path substitution, file-id assignment, and crate graph debug formatting. It intentionally does not depend on Cargo metadata or sysroot source data.

## Integration Points

The snapshot is a baseline for rust-project json integration. It anchors expectations for more complex json fixtures that add cfg groups, crate attrs, build labels, dependencies, or proc macros.

## Risks

Default cfg injection changes will alter this output. Because the graph has only one crate and no dependencies, it cannot catch dependency resolution, sysroot public dependency handling, environment merging, or proc-macro path issues.

## Test and Build Signals

The expected test signal is a stable one-crate graph with edition 2018, local origin, name `hello_world`, no dependencies, empty env, and cfg options exactly reflecting the json baseline plus workspace-member defaults.
