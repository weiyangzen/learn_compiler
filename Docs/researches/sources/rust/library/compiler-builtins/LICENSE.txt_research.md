# Research: sources/rust/library/compiler-builtins/LICENSE.txt

## Purpose

This file records the licensing terms for the `compiler-builtins` repository and embeds the relevant license texts. It clarifies the license expression for `compiler-builtins`, `libm`, and contributor work.

## Important APIs/Data Structures

The important "data" is legal metadata: `compiler-builtins` is available under `MIT AND Apache-2.0 WITH LLVM-exception`; `libm` is available under MIT; original non-derivative contributions are accepted under `MIT OR Apache-2.0 OR Apache-2.0 WITH LLVM-exception`. The file then includes the MIT license, Apache License 2.0, and LLVM exception text.

## Control Flow

There is no program control flow. Consumers and publishing tools read this file as licensing documentation, while manifests reference compatible SPDX-like license expressions.

## Dependencies

The file depends on consistency with package manifests such as `Cargo.toml`, crate-level license fields, and any vendored or subtree-synced source licensing requirements.

## Integration Points

It integrates with crate publishing metadata, distribution compliance, downstream consumers, and rustc subtree synchronization. It also frames what license terms contributors accept by contributing to this repository.

## Risks

The main risks are inconsistency between this file and Cargo manifest license fields, accidental removal of required license text, or misunderstanding the combined `AND` expression for compiler-builtins versus the more permissive contribution statement.

## Test/Build Signals

There is no build-time test in this file. Practical signals are packaging/release checks, review of manifest license fields, and downstream compliance scans that expect the license texts to be present.
