# Research: sources/rust/compiler/rustc_builtin_macros/src/contracts.rs

## Purpose
Implements builtin contract attributes for requires/ensures clauses by injecting internal contract clause tokens into function signatures.

## Important APIs/Data Structures
- `ExpandRequires` and `ExpandEnsures` implement `AttrProcMacro`.
- `expand_contract_clause_tts` builds the internal clause token tree using `kw::ContractRequires` or `kw::ContractEnsures`.
- `expand_contract_clause` scans annotated function tokens and inserts the generated clause before `where` or the function body.

## Control flow
The attribute-specific expanders delegate to `expand_contract_clause_tts`. The shared scanner copies tokens until it finds `fn`, rejects non-functions and async/gen functions, then searches for the `where` token or final brace-delimited body. It calls an injection callback to append the internal contract clause, then copies the rest of the function tokens while validating that a body exists.

## Dependencies
Uses rustc tokenstream APIs, `AttrProcMacro`, `ExtCtxt`, `Span`, contract keywords from `rustc_span::symbol::kw`, and rustc diagnostics.

## Integration points
Acts as an attribute proc-macro-like builtin that transforms raw tokens before later parsing/lowering recognizes internal contract syntax. It connects user attributes to compiler-internal function contract representation.

## Risks
Manual token-tree scanning is brittle around unusual function syntax, macros, async/gen, where clauses, and missing bodies. It intentionally rejects unsupported forms. Spacing and delimiter choices must produce parseable internal tokens.

## Test/build signals
Tests should cover requires and ensures on normal functions, functions with where clauses, non-function targets, declarations without bodies, async/gen rejection, and token spacing regressions.
