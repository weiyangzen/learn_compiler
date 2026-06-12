# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/autodiff.rs

## Purpose
This file parses the internal `rustc_autodiff` attribute into structured autodiff metadata.

## Important APIs and Data Structures
`RustcAutodiffParser` implements `SingleAttributeParser` for `sym::rustc_autodiff`. It produces `AttributeKind::RustcAutodiff`, either `None` for no arguments or a boxed `RustcAutodiff` containing `DiffMode`, width, input activities, and return activity. Activities are stored in `ThinVec`.

## Control Flow
`convert` accepts no args as a marker form. For list syntax, it parses the first meta item as a diffusion mode, optionally parses the next literal integer as width with default `1`, then parses remaining meta items as `DiffActivity` values. The final activity is popped as the return activity; all earlier activities are input activities. Invalid modes, activities, non-identifiers, and missing return activity produce diagnostics through `AcceptContext`.

## Dependencies
The file depends on `rustc_ast::expand::autodiff_attrs::{DiffActivity, DiffMode}`, `rustc_hir::attrs::{AttributeKind, RustcAutodiff}`, HIR `Target`/`MethodKind`, `LitKind`, `thin_vec`, and parser/context helpers from `rustc_attr_parsing`.

## Integration Points
Allowed targets cover free functions and inherent, trait, trait-body, and trait-impl methods. The output is consumed by later autodiff expansion or checking paths that interpret mode, width, and activity layout.

## Risks
The parser's positional grammar is compact and order-sensitive. Width parsing silently defaults to `1` unless the next item is an integer literal convertible to the expected type, so malformed width-like inputs can fall into activity parsing and produce different diagnostics. The last activity is always treated as return activity.

## Test/Build Signals
Tests should cover no-arg form, each supported `DiffMode`, explicit and default width, missing activities, invalid activities, literal-in-activity position, and all allowed method/function targets.
