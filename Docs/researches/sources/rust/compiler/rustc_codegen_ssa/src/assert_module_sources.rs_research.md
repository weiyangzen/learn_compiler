# Research: sources/rust/compiler/rustc_codegen_ssa/src/assert_module_sources.rs

## Purpose

`assert_module_sources.rs` implements a test-only incremental compilation assertion pass. It checks crate-level `rustc_*cgu*` annotations against actual codegen-unit reuse so incremental tests can state which object files should be reused or regenerated.

## Important APIs and Data Structures

- `assert_module_sources` drives the pass for a `TyCtxt` and a backend-provided reuse recording callback.
- `AssertModuleSource` holds the type context, available CGU names, and a `CguReuseTracker`.
- `CguReuse` records `No`, `PreLto`, or `PostLto` reuse and implements diagnostics formatting.
- `ComparisonKind` distinguishes exact expectations from "at least" expectations.
- `CguReuseTracker` stores actual reuse and expected reuse in unordered maps, with disabled mode when query-dep-graph data is unavailable.

## Control Flow

The pass ignores dependency tracking, exits unless incremental compilation is enabled, collects current codegen-unit names, parses crate attributes, calls the backend callback to record actual reuse, optionally prints reuse rows with `-Zprint-mono-items`, then checks expectations.

Attribute checking maps old and fine-grained attribute forms to expected reuse and comparison modes, requires `-Zquery-dep-graph`, filters by matching `cfg`, validates the user CGU path starts with the crate name, reconstructs the canonical CGU name with `CodegenUnitNameBuilder`, verifies it exists, and records the expectation. Final checking compares actual against expected and emits errors or fatal diagnostics for missing records.

## Dependencies

The file depends on rustc HIR attribute parsing, `TyCtxt`, monomorphization partitioning, `CodegenUnitNameBuilder`, session config, diagnostic types from `crate::errors`, unordered collections, spans/symbols, and tracing.

## Integration Points

Backends call `assert_module_sources` and pass a closure that fills `CguReuseTracker` with actual reuse decisions. Incremental UI tests use the crate-level attributes described in the module docs to validate reuse across revisions.

## Risks

The pass is intentionally test-only but can perturb diagnostics if attributes are malformed. The `cfg` mechanism is used instead of `cfg_attr` to avoid HIR changes, so filtering must remain correct. CGU name reconstruction must match partitioning logic. Disabled tracker mode must not silently accept expectations when `query_dep_graph` is required.

## Test and Build Signals

Signals include incremental compilation tests with `rustc_partition_reused`, `rustc_partition_codegened`, and `rustc_expected_cgu_reuse`; diagnostics for nonexistent or malformed module names; reuse print output when requested; and no effect when incremental mode is off.
