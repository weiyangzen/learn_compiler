# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/test_data/output/rust_project_cfg_groups.txt

## Purpose

`rust_project_cfg_groups.txt` is the expected crate graph rendering for the `cfg-groups.json` rust-project fixture. It verifies that named cfg groups and direct crate cfgs are expanded into per-crate `CfgOptions`.

## Important APIs and Data Structures

- The output contains two local `CrateBuilder` entries: `hello_world` and `other_crate`.
- Both crates are edition 2018, have no dependencies, no crate attrs, and use `$ROOT$` as proc-macro cwd.
- `hello_world` has cfgs from `group1` and `group2`.
- `other_crate` has cfgs from `group2` plus direct cfgs `group2_cfg=fourth_config` and `unrelated_cfg`.
- Both crates include workspace-member cfgs `rust_analyzer`, `test`, and `true`.

## Control Flow

The snapshot reflects project-json graph construction: parse crate entries, resolve root modules to file ids, expand cfg group names into cfg atoms, merge direct crate cfgs, add workspace-member defaults, and render the resulting crate graph.

## Dependencies

This output depends on `cfg-groups.json`, file-id assignment in the test harness, cfg atom parsing, cfg option ordering, and crate graph debug formatting. Target data is intentionally absent and rendered as `test has no target data`.

## Integration Points

The file is the oracle for cfg-group support in project-model. It connects json decoding, group lookup, cfg option construction, workspace-member cfg injection, and rendered graph comparison.

## Risks

Cfg option ordering and duplicate-key semantics are visible in this snapshot. `other_crate` must retain both values for `group2_cfg`; deduplicating by key would be incorrect. Missing workspace-member defaults would also show up in this file.

## Test and Build Signals

Passing output should show two crates with the expected cfg sets. `hello_world` should include `group1_cfg=some_config`, `group1_other_cfg=other_config`, and `group2_cfg=yet_another_config`; `other_crate` should include both `group2_cfg` values and `unrelated_cfg`.
