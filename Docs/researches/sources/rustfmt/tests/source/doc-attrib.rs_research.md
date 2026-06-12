# Research: sources/rustfmt/tests/source/doc-attrib.rs

## Purpose

This rustfmt source fixture declares in-file formatting directives: `rustfmt-wrap_comments: true`, `rustfmt-normalize_doc_attributes: true`.

## Important APIs and Data Structures

Visible Rust surfaces include functions: `f`, `g`, `foo`; structs: `A`, `B`, `C`, `Params`, `ContradictAccessors`, `mbedtls_mpi`; modules: `tests`, `issue_2620`; attributes: `doc = " The `nodes` and `edges` method each return instantiations of `Cow<[T`, `doc = " Level 1 comment"`, `doc = " Level 2 comment"`, `doc = " Level 3 comment"`, `doc = " Level 4 comment"`, `doc = " item doc attrib comment"`, and 20 more.

## Control Flow

The rustfmt test harness reads this source fixture, parses the Rust syntax where possible, applies the active configuration, emits formatted output, and compares it with the matching target fixture. The directory name and leading directives supply the option-specific scenario for this run.

## Dependencies

The fixture depends on rustfmt configuration parsing, Rust use-tree syntax, Rust module syntax, conditional compilation attributes, comment and doc-comment rewriting. Most identifiers are syntactic inputs for formatting tests rather than linked dependencies.

## Integration Points

It integrates with rustfmt source/target comparison tests under `sources/rustfmt/tests/source` and contributes coverage for comments, imports, modules, method chains, attributes, cfg gates.

## Risks

Key risks are misinterpreting option-specific expected formatting; dropping, moving, or over-wrapping comments; changing cfg-gated item association; changing import grouping or comment ownership.

## Test and Build Signals

The main signal is the rustfmt test suite producing output identical to the matching target fixture, with no parser panic and no unintended module traversal failure. Leading directives: `rustfmt-wrap_comments: true` `rustfmt-normalize_doc_attributes: true`
