# Research: sources/rust-clippy/clippy_lints_internal/src/internal_paths.rs

## Purpose

This file centralizes `PathLookup` constants used by Clippy internal lints to recognize rustc and Clippy APIs without repeatedly spelling def paths.

## Important APIs/Data Structures

Every exported item is a `pub static PathLookup`. The file uses `type_path!` for type/module paths and `value_path!` for functions or associated functions. Constants cover rustc concepts such as `Applicability`, lint contexts, `Lint`, `Symbol`, `SyntaxContext`, and `TyCtxt`, plus Clippy utilities such as `MaybeDef`, `MsrvStack`, `PathLookup::new`, and `span_lint_and_then`.

## Control Flow

There is no runtime control flow. The file is declarative: each macro invocation builds a static lookup object that downstream lints query with methods such as `matches`, `matches_ty`, `matches_path`, or `get`.

## Dependencies

It depends on `clippy_utils::paths::{PathLookup, PathNS}` and path construction macros from `clippy_utils`. It imports `sym` to support those macros' generated symbol paths.

## Integration Points

The internal lint modules import this file to identify target APIs. Examples include `CollapsibleCalls` matching `SPAN_LINT_AND_THEN`, `MsrvAttrImpl` matching `EARLY_LINT_PASS` and `MSRV_STACK`, `UnnecessaryDefPath` matching `PATH_LOOKUP_NEW`, `UnusualNames` matching common parameter types, and `Symbols` inspecting rustc/clippy symbol modules.

## Risks

Path lookups are brittle when rustc moves APIs or Clippy utility modules are renamed. The `TY_CTXT` entry intentionally carries an `expect` for `unnecessary_def_path`, so changes to that internal lint can create self-linting friction. Unused `PathNS` import may be required by macro expansion rather than direct code.

## Test/Build Signals

The primary signal is successful compilation of all internal lints using these constants. UI tests for the dependent lints indirectly validate that the paths still resolve and match expected definitions.
