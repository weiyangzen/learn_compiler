# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/generate_documentation_template.rs

## Purpose

This file implements documentation-generation assists. `generate_documentation_template` inserts a rustdoc template above a function, while `generate_doc_example` inserts an examples section into existing function documentation.

## Important APIs and Data Structures

- `generate_documentation_template` operates on an `ast::Name` whose parent is an `ast::Fn`.
- `generate_doc_example` operates from an `ast::Comment` token and supports documented functions.
- `make_example_for_fn` builds a doctest skeleton with imports, receiver setup, mutable argument setup, function call, and assertions.
- Section builders include `introduction_builder`, `panics_builder`, `errors_builder`, and `safety_builder`.
- Helper functions identify public functions, trait contexts, receiver names, return values, panic signals, mutable parameters, and module paths.

## Control Flow

The template assist first rejects functions in trait impls and functions that already have doc comments. It then builds a short introductory line, falling back to `"."`, and conditionally appends `# Panics`, `# Errors`, and `# Safety` sections. The result is converted into `///` lines with the function's indent and inserted at the function start.

The example assist starts from a doc comment, locates the documented item, and currently supports functions. It rejects private functions and trait definitions, builds a use path to the item, creates placeholder initialization for `self` or `&mut` parameters, emits an appropriate call expression, and adds `assert_eq!` checks for return values or mutated values. The example block is inserted after the last existing doc comment.

## Dependencies

This file uses HIR APIs for function visibility, assoc-item container checks, return type inspection, crate/module path construction, and access mode checks. It uses syntax AST and token helpers for doc comments, indentation, parameter extraction, and generated doc text. It also depends on `itertools`, `stdx::format_to`, and `stdx::to_lower_snake_case`.

## Integration Points

The assists are registered as `generate_documentation_template` and `generate_doc_example`. They integrate with semantic analysis through `ctx.sema`, with assist insertion through `Assists`, and with rustdoc conventions by emitting `///` comments, `# Examples`, code fences, and common section headings.

## Risks

The generated text is heuristic. Panic detection scans the function body as text for assertions, `panic!`, `unwrap`, and `expect`, so it can miss macro aliases or produce false positives. Result detection checks whether the return type string contains `Result`, not whether it resolves to the standard result type. Doctest generation requires public visibility through all parent modules and cannot currently handle trait definitions. Receiver and argument placeholder generation covers common patterns but falls back to incomplete placeholders for complex patterns.

## Test and Build Signals

The file contains a large test module covering template insertion, public/private visibility, trait impl rejection, getters/setters/new-style introductions, panic/error/safety sections, doctest examples, unsafe calls, mutable receivers, parameter handling, crate/module paths, and return-value assertions.
