# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/test_data/output/rust_project_crate_attrs.txt

## Purpose

`rust_project_crate_attrs.txt` is the expected crate graph rendering for the `crate-attrs.json` rust-project fixture. It validates that crate attributes from json are preserved in the crate graph.

## Important APIs and Data Structures

- The output contains one local `CrateBuilder` entry named `foo`.
- The crate uses edition 2024, root file id 1, no dependencies, and no version.
- `basic.crate_attrs` contains rendered inner attributes for `no_std`, `feature(f16,f128)`, and `crate_type = "lib"`.
- `cfg_options` contains `rust_analyzer`, `test`, and `true`.

## Control Flow

The snapshot reflects project-json loading of one crate. The crate attrs list is converted to inner attribute strings before being passed to the crate graph builder. Workspace-member defaults are then added to cfg options and the crate graph is rendered.

## Dependencies

This output depends on `crate-attrs.json`, edition 2024 parsing, attribute normalization, file-id assignment, and crate graph debug formatting. Target data is absent and rendered as `test has no target data`.

## Integration Points

The file tests the connection between project-json crate metadata and downstream analysis inputs stored in `CrateData`. It is a focused oracle for crate attribute transport through project-model.

## Risks

Dropping or misformatting crate attrs can alter analysis of `no_std`, feature gates, and crate type. Since the fixture has only one crate and no dependencies, it will not catch regressions in dependency graph construction or sysroot behavior.

## Test and Build Signals

A passing result should show exactly one edition 2024 crate named `foo` with the three expected inner attrs, no dependencies, local origin, and cfg options `rust_analyzer`, `test`, and `true`.
