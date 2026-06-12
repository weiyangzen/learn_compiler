# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/test_data/cfg-groups.json

## Purpose

`cfg-groups.json` is a `rust-project.json` fixture for validating named cfg group expansion. It ensures project-model can define reusable cfg lists at the project level and apply them to individual crate entries alongside crate-local cfg values.

## Important APIs and Data Structures

- Top-level `sysroot_src: null` disables explicit sysroot source in the fixture.
- Top-level `cfg_groups` maps group names to arrays of cfg strings.
- Crate entries use `display_name`, `root_module`, `edition`, `cfg_groups`, `cfg`, `deps`, and `is_workspace_member`.
- `group1` expands to two key-value cfgs, while `group2` expands to one key-value cfg.
- `other_crate` combines `cfg_groups` with direct `cfg` entries, including a second value for `group2_cfg`.

## Control Flow

The fixture is parsed into a project-json model. During crate graph construction, each crate's `cfg_groups` names are resolved against the top-level map and inserted into the crate's cfg options. Direct `cfg` entries are then merged with group-derived cfgs. Because both crates are workspace members, the graph path also adds `rust_analyzer`, and the test configuration adds `test`.

## Dependencies

This file depends on the project-json schema understood by project-model and on path substitution for `$ROOT$src/lib.rs`. Its expected behavior is captured by `test_data/output/rust_project_cfg_groups.txt`, which renders the resulting `CfgOptions` per crate.

## Integration Points

The fixture exercises `project_json_to_crate_graph` cfg assembly. It specifically integrates top-level json cfg group decoding with per-crate cfg list handling, workspace-member cfg injection, and rendered crate graph snapshot tests.

## Risks

Incorrect group lookup would silently omit cfgs or attach cfgs to the wrong crate. Merge behavior must allow multiple values for the same cfg key, as `other_crate` contains both `group2_cfg="yet_another_config"` from the group and `group2_cfg="fourth_config"` directly. Unknown group handling is not covered by this fixture.

## Test and Build Signals

The expected graph output should show `hello_world` with `group1_cfg=some_config`, `group1_other_cfg=other_config`, and `group2_cfg=yet_another_config`. It should show `other_crate` with `group2_cfg=fourth_config`, `group2_cfg=yet_another_config`, and `unrelated_cfg`. Both crates should also include `rust_analyzer`, `test`, and `true`.
