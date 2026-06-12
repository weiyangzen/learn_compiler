# Research: sources/rust/src/tools/clippy/clippy_lints/src/macro_use.rs

## Purpose
This file implements `MACRO_USE_IMPORTS`, suggesting direct macro imports instead of `#[macro_use]` in Rust 2018+ code.

## Important APIs/Data Structures
`MacroUseImports` stores macro-use imports, collected macro expansion callsite spans, and `MacroRefData` records observed macro names. `push_unique_macro` and `push_unique_macro_pat_ty` collect macro references from expression/statement/item/pattern/type expansion spans.

## Control Flow
During item checking, the pass records `#[macro_use] use ...` imports from external modules and enumerates macro children of the imported module. During expression, statement, pattern, type, and expanded-item checks, it records unique macro call names. At crate end it matches observed macro uses against imported macro definitions, groups imports by root path, and if all macro refs were handled, suggests deleting the attribute and adding a direct `use root::{macros...};`.

## Dependencies
It uses edition detection, HIR attributes, module children, macro definition resolution, span source callsite/callee APIs, snippets, `FxHashSet`, `BTreeMap`, and diagnostic suggestions.

## Integration Points
This is a standalone late lint pass declared with `impl_lint_pass`. It relies on the compiler visiting macro-expanded nodes to infer which `#[macro_use]` imports are actually used.

## Risks
If any macro reference remains unmatched, the pass suppresses all suggestions to avoid incorrect imports. Path grouping/deduplication is conservative and can be confused by complex macro-generated imports or ambiguous names.

## Test/Build Signals
Tests should include Rust 2018+ only behavior, external module macro imports, multiple macros from one root, duplicate names, path-qualified macro calls, macro uses in patterns/types/items, and cases with unhandled macro refs.
