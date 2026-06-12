# Research: sources/rust/src/tools/clippy/clippy_lints/src/disallowed_methods.rs

## Purpose
This module implements `DISALLOWED_METHODS`, a configuration-driven style lint that warns on configured function, constructor, and associated function calls.

## Important APIs/Data Structures
`DisallowedMethods` stores a `DefIdMap` from target function definitions to configured path metadata. The map is built from `conf.disallowed_methods` in value namespace and accepts functions, function constructors, and associated functions.

## Control Flow
`check_expr` skips desugared expressions, then detects direct path calls via `qpath_res` and method calls via `type_dependent_def_id`. If the resolved `DefId` is configured, it emits at either the whole path span or the method-name span.

## Dependencies
The lint depends on Clippy configuration, path resolution, HIR call/method matching, rustc `DefKind`, type-dependent method resolution, and diagnostic amendments.

## Integration Points
It is inactive without configuration and integrates with `DisallowedPath` to include user-specified reasons or replacements in diagnostics.

## Risks
Desugared calls are skipped to avoid warning on compiler-generated code, which can also hide calls arising from syntax sugar. Accurate method resolution requires typeck; unresolved or macro-obscured calls may not lint.

## Test/Build Signals
Tests should include free functions, inherent methods, trait methods, constructors, replacements, reasons, desugared expressions that should be ignored, and invalid/allow-invalid configuration behavior.
