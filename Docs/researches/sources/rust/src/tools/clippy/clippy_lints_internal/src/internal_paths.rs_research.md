# Research: sources/rust/src/tools/clippy/clippy_lints_internal/src/internal_paths.rs

## Purpose
This file centralizes `PathLookup` constants used by Clippy's internal lints to recognize rustc and Clippy utility APIs by definition path instead of by ad hoc string checks.

## Important APIs/Data Structures
Every exported item is a `pub static PathLookup`. The file uses `type_path!` for type/module paths and `value_path!` for functions or associated functions. Notable entries include rustc concepts such as `APPLICABILITY`, `LATE_CONTEXT`, `LINT`, `SYNTAX_CONTEXT`, and `TY_CTXT`, plus Clippy concepts such as `MAYBE_DEF`, `MSRV_STACK`, `PATH_LOOKUP_NEW`, and `SPAN_LINT_AND_THEN`.

## Control Flow
There is no runtime control flow in this file. The macros expand into path lookup data that other lint passes query with methods such as `matches`, `matches_ty`, `matches_path`, or `get`.

## Dependencies
The file depends on `clippy_utils::paths::{PathLookup, PathNS}` and Clippy path macros. It also imports `sym` because the macros expect symbol support.

## Integration Points
Nearly every internal lint in this group uses these constants to identify rustc or Clippy definitions. `unnecessary_def_path` explicitly lints some uses of these path lookups when a diagnostic item or lang item would be preferable.

## Risks
If upstream paths move, stale constants silently reduce lint coverage or produce false negatives. The `TY_CTXT` entry carries an `expect` for `unnecessary_def_path`, showing that uniform internal checking sometimes intentionally keeps a def-path lookup.

## Test/Build Signals
Compilation verifies that the path macros still resolve syntactically. Behavioral signals come from internal lint UI tests that depend on these lookups matching actual definitions.
