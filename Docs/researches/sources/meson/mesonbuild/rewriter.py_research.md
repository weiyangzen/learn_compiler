# Research: sources/meson/mesonbuild/rewriter.py

## Purpose

This file implements Meson's source rewriter command for modifying existing `meson.build` files. It can add/remove sources and targets, edit selected keyword arguments, modify project default options, and return JSON info using Meson's AST introspection and printer infrastructure.

## Important APIs/Data Structures

- `add_arguments()` defines `meson rewrite` subcommands for `target`, `kwargs`, `default-options`, and raw JSON `command`.
- `RewriterException` represents command/schema failures.
- `RequiredKeys` validates command dictionaries, fills defaults, checks types, and validates choices.
- `MTypeBase` and subclasses `MTypeStr`, `MTypeBool`, `MTypeID`, `MTypeList`, `MTypeStrList`, and `MTypeIDList` abstract safe AST construction and list mutation for supported kwarg types.
- `rewriter_keys` and `rewriter_func_kwargs` define accepted command schemas and editable kwargs.
- `Rewriter` owns the `IntrospectionInterpreter`, pending modified/removed/added AST nodes, command dispatch, info collection, and source rewrite application.

## Control Flow

`run()` configures logging, sets up the Visual Studio environment, creates a `Rewriter`, analyzes the source tree, translates CLI options or JSON into command dictionaries, processes each command, applies changes, and re-analyzes between commands when needed.

`Rewriter.analyze_meson()` runs the AST introspection interpreter. `process()` dispatches to `process_default_options()`, `process_kwargs()`, or `process_target()`. Default-option changes are implemented as project `default_options` kwarg regex removals followed by additions after validating option names and values against coredata's option store.

`process_kwargs()` locates the project, target, or dependency function node, reports current kwargs for `info`, or mutates supported kwargs by deleting, setting, adding, removing exact values, or removing regex matches. Modified kwargs are written back as `IdNode` keys.

`process_target()` finds target nodes by ID, name, or assignment variable. It adds/removes source or `extra_files` entries through dataflow-aware candidate selection, creates new target/function assignment nodes, removes target assignment/function nodes, or emits target info. Edited source lists are sorted with Meson's pathname sort key.

`apply_changes()` serializes modified AST nodes with `AstPrinter`, loads affected files, computes line/column offsets, replaces or removes node ranges in reverse source order, appends new nodes, and writes files back.

## Dependencies

This file depends on Meson's AST interpreter/printer/visitors, parser node classes, introspection target/dependency objects, `UnknownValue`, `flatten()`, `environment.build_filename`, `mlog`, `setup_vsenv`, `relpath`, `pathname_sort_key`, and `IntrospectionEncoder`. It uses `json`, `os`, `re`, `sys`, `codecs`, `Path`, and `functools.wraps`.

## Integration Points

The rewriter is a CLI-facing tool but is tightly coupled to Meson's AST and introspection model. It edits real `meson.build` source files, validates default options against coredata, emits JSON compatible with introspection encoding, and relies on dataflow produced by `IntrospectionInterpreter` to avoid editing shared source lists that affect multiple targets.

## Risks

- Dataflow analysis is conservative but imperfect; comments in the file document known limitations around indexed list use.
- Source editing uses line/column offsets and AST node ranges, so parser/printer position mistakes can corrupt files.
- Only simple AST node forms are safely mutable; complex expressions are skipped or unsupported.
- `target_add` creates files if missing and appends generated code, which can surprise callers.
- Multiple target/dependency matches require unique IDs, and skip-errors mode may leave partial changes.
- Regex removal for list values can remove more than intended if callers supply broad patterns.

## Test/Build Signals

Useful signals include rewriter CLI tests for adding/removing target sources, `extra_files`, target creation/removal, kwarg set/delete/add/remove/remove_regex/info, default-options set/delete, JSON command files, duplicate target names, complex source expressions, shared source lists, missing source files, skip-errors mode, formatting preservation enough for parser round trips, and successful `meson setup` after rewritten files.
