# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/test_data/hello-world-project.json

## Purpose

`hello-world-project.json` is the minimal `rust-project.json` fixture for a single workspace crate. It validates the simplest json-to-crate-graph path without sysroot source, dependencies, cfg groups, custom attrs, or runnable metadata.

## Important APIs and Data Structures

- Top-level `sysroot_src: null` avoids explicit sysroot loading in the fixture.
- The single crate has `display_name: "hello_world"`, `root_module: "$ROOT$src/lib.rs"`, `edition: "2018"`, no dependencies, and `is_workspace_member: true`.
- No `cfg`, `env`, `crate_attrs`, build metadata, or proc-macro fields are present.

## Control Flow

The json project loader parses the crate, resolves `$ROOT$src/lib.rs`, and `project_json_to_crate_graph` creates one local crate graph node. Because it is a workspace member under test settings, default cfg options include `rust_analyzer`, `test`, and `true`.

## Dependencies

This file depends only on the base `rust-project.json` schema and root path placeholder handling. Its rendered expectation is `test_data/output/rust_project_hello_world_project_model.txt`.

## Integration Points

The fixture is a baseline for project-json loading and crate graph creation. More complex fixtures in this group add cfg groups, crate attrs, or build labels on top of the same basic crate entry shape.

## Risks

As a minimal fixture, it can catch regressions in default crate creation but not dependency wiring, sysroot integration, target-specific cfgs, or proc macro handling. Any change to default workspace-member cfg injection will alter this snapshot.

## Test and Build Signals

The expected output should contain one local crate named `hello_world`, edition 2018, no dependencies, no crate attrs, root file id 1, and cfg options `rust_analyzer`, `test`, and `true`. Target data is expected to be absent in the fixture output.
