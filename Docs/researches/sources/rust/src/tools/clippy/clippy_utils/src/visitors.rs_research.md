# Research: sources/rust/src/tools/clippy/clippy_utils/src/visitors.rs

## Purpose
This file provides shared HIR visitor utilities used by Clippy lints. It is part of the listed Clippy subset and defines behavior that other files in this work item exercise through cargo, compiletest, or lintcheck flows. The file has 800 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Detected Rust declarations include `fn descend`, `fn from`, `fn visit`, `fn for_each_expr_without_closures`, `fn visit_expr`, `fn visit_ty`, `fn visit_pat`, `fn visit_qpath`, `fn visit_nested_item`, `fn for_each_expr`, `fn maybe_tcx`, `fn visit_anon_const`, and additional helpers. Notable attributes/features include `#[expect(clippy::too_many_lines)]`.

## Control Flow
visitor callbacks walk Rust syntax/HIR nodes and can short-circuit or prune descent.

## Dependencies
The file imports `use crate::get_enclosing_block`, `use crate::msrvs::Msrv`, `use crate::qualify_min_const_fn::is_stable_const_fn`, `use crate::res::MaybeResPath`, `use crate::ty::needs_ordered_drop`, `use core::ops::ControlFlow`, `use rustc_ast::visit::{VisitorResult, try_visit}`, `use rustc_hir::def::{CtorKind, DefKind, Res}`, among others.

## Integration Points
Integrated by Clippy lint implementations that need reusable HIR traversal primitives and return-expression discovery.

## Risks
panic-prone `unwrap`/`expect` calls are acceptable in many tests/tools but can obscure setup failures; unsafe code or unsafe lint fixtures must preserve exact diagnostics; visitor pruning can miss nested HIR nodes if descent rules change.

## Test/Build Signals
Signals come from successful compilation of the owning crate and downstream tests that exercise this module.
