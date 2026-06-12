# Research: sources/rust-clippy/clippy_lints/src/ptr/ptr_arg.rs

## Purpose
Suggests accepting more general borrowed types instead of `&Vec`, `&String`, `&PathBuf`, or `&Cow`, and adjusts simple body method calls when possible.

## Important APIs/Data Structures
Key entry points are `check_body` and `check_trait_item`. Supporting structures include `PtrArg`, `PtrArgResult`, `PtrArgReplacement`, `RefPrefix`, and `DerefTy`.

## Control Flow
`check_fn_args` identifies reference parameters to owned collection/string/path/Cow types and computes their dereferenced target type. For bodies, `check_ptr_arg_usage` follows simple parameter bindings, records method renames such as `.clone()` to `.to_owned()`, and skips when usage requires the owned type. Diagnostics include multipart type and body replacements.

## Dependencies
Uses HIR visitors, ABI checks, lint allowance checks, diagnostic item names, source spans, type inference and trait obligation evaluation for `dyn Trait`, and known Vec method shadowing data.

## Integration Points
Called from `ptr/mod.rs` for trait declarations and function bodies. Trait item reporting is declaration-only; body reporting can include usage replacements.

## Risks
Usage analysis is intentionally conservative and skips complex bindings or owned-specific method requirements. Cow lifetime handling avoids cases where the return type depends on the Cow lifetime.

## Test/Build Signals
Tests should cover `&Vec`, `&String`, `&PathBuf`, `&Cow`, mutable references, lifetimes, trait items, extern ABI exclusion, clone/as_str/as_path rewrites, binding propagation, dyn trait constraints, and lint allowances.
