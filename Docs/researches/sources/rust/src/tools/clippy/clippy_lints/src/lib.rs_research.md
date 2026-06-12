# Research: sources/rust/src/tools/clippy/clippy_lints/src/lib.rs

## Purpose
This file is the central module and registration point for the Clippy lint crate. For this work item, its relevant role is declaring the selected lint modules and registering their early/late lint passes with rustc's `LintStore`.

## Important APIs/Data Structures
Key APIs are `explain(name: &str)` and `register_lint_passes(store, conf)`. `explain` finds declared lint metadata, prints sanitized explanations, and prints configuration metadata for matching lints. `register_lint_passes` registers renamed/removed lints, pre-expansion passes, shared collector state, early passes, and late passes. Shared state includes `FormatArgsStorage` and `AttrStorage`.

## Control Flow
The module declaration section lists all lint modules, including every lint file in this work item. Registration starts with deprecated lint aliases/removals, then pre-expansion attributes, then an early-pass array, and finally a late-pass array. Selected early integrations include `literal_representation`, `large_include_file`, and `let_with_type_underscore`; selected late integrations include `len_zero`, `len_without_is_empty`, `loops`, `lifetimes`, `let_if_seq`, `large_enum_variant`, `items_after_statements`, `item_name_repetitions`, `large_stack_arrays`, `large_const_arrays`, `let_underscore`, `large_futures`, `iter_not_returning_iterator`, and another late registration for `large_include_file`.

## Dependencies
The file depends on `clippy_config` for configuration and explanation metadata, Clippy utility storage for format args and attributes, rustc lint traits, `TyCtxt`, synchronization trait aliases, and all declared lint modules.

## Integration Points
Every lint pass in the selected set becomes active through this file. `loops` acts as an aggregate module for the selected loop helper files, while standalone modules expose pass constructors or unit structs directly to the arrays.

## Risks
Registration order can matter when collectors feed later passes or when diagnostics overlap. Dual early/late registration, such as `large_include_file`, must be intentional. Adding or removing module declarations must stay consistent with generated lint metadata and update tooling comments.

## Test/Build Signals
Build signals are compile-time resolution of all module names and pass constructors, plus successful creation of early and late pass arrays. Tests for individual lints implicitly validate this registration when Clippy's UI test harness can trigger the lint by name.
