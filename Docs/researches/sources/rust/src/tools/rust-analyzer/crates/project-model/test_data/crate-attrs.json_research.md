# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/test_data/crate-attrs.json

## Purpose

`crate-attrs.json` is a `rust-project.json` fixture for validating crate-level attributes in project-model. It checks that raw json attribute entries are converted into crate attributes on the resulting crate graph node.

## Important APIs and Data Structures

- Top-level `sysroot_src: null` keeps sysroot source out of the fixture.
- The single crate has `display_name: "foo"`, `root_module: "$ROOT$src/lib.rs"`, `edition: "2024"`, no dependencies, and `is_workspace_member: true`.
- `crate_attrs` contains `no_std`, `feature(f16,f128)`, and `crate_type = "lib"`.

## Control Flow

The project-json loader parses the crate entry and normalizes the `crate_attrs` list into inner crate attributes. `project_json_to_crate_graph` loads the root module, creates one local crate graph node with edition 2024, attaches the converted attributes, and adds workspace-member cfgs.

## Dependencies

This fixture depends on the project-json crate schema, edition parsing for Rust 2024, root path substitution through `$ROOT$`, and crate graph rendering. Its expected output is `test_data/output/rust_project_crate_attrs.txt`.

## Integration Points

The file integrates the json crate attribute field with `CrateGraphBuilder::add_crate_root`. It also exercises the same workspace-member cfg path used by ordinary json projects: `rust_analyzer`, `test`, and `true` appear in the rendered cfg options.

## Risks

Attribute normalization must preserve syntax and ordering well enough for downstream parsing. Incorrect handling could drop `no_std`, disable unstable feature gates, or change the crate type seen by later analysis. The fixture has no dependencies or sysroot, so it does not cover attribute interaction with dependency resolution.

## Test and Build Signals

The expected output should contain exactly one crate named `foo`, edition 2024, no dependencies, and crate attrs rendered as `#![no_std]`, `#![feature(f16,f128)]`, and `#![crate_type = "lib"]`. The crate should retain local origin and workspace-member cfgs.
