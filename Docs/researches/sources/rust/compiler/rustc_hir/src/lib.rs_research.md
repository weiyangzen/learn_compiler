# Research: sources/rust/compiler/rustc_hir/src/lib.rs

## Purpose
Crate root for `rustc_hir`, exposing HIR data types and helper modules used across the compiler. It configures unstable feature gates required by the crate and wires public exports for common HIR, definition, lang-item, stability, and target APIs.

## Important APIs/Data Structures
- Public modules include `attrs`, `def`, `def_path_hash_map`, `definitions`, `diagnostic_items`, `intravisit`, `lang_items`, `limit`, `lints`, `pat_util`, `target`, and `weak_lang_items`.
- Private modules include `arena`, `hir`, `stability`, and `stable_hash_impls`.
- Re-exports include `hir::*`, `LangItem`, `LanguageItems`, `rustc_span::def_id`, `rustc_hir_id::*`, version attributes, stability data structures, `MethodKind`, and `Target`.
- `arena_types!(rustc_arena::declare_arena)` connects HIR arena allocation declarations.

## Control Flow
There is no runtime control flow beyond module initialization and macro expansion. The file is primarily declarative: enable features, declare modules, re-export commonly consumed APIs, and include tests behind `#[cfg(test)]`.

## Dependencies
Depends on other rustc crates through module contents and re-exports, notably `rustc_ast`, `rustc_span`, `rustc_hir_id`, and `rustc_arena`. Feature gates such as `variant_count`, `associated_type_defaults`, and `default_field_values` are required by downstream HIR definitions.

## Integration Points
Consumers import `rustc_hir` as the canonical crate for HIR types, visitors, IDs, target classification, stability metadata, and lang items. `extern crate self as rustc_hir` supports paths that refer back to this crate internally or from macro-generated code.

## Risks
Public re-export changes are high blast radius because many compiler crates depend on this namespace. Feature-gate or module ordering changes can affect macro expansion and tidy expectations. The crate-level recursion limit may matter for deeply nested generated types.

## Test/Build Signals
The crate disables lib doctests and uses `#[cfg(test)] mod tests`. Build failures here usually surface as unresolved module/export errors across multiple compiler crates. The local `tests.rs` file provides at least one unit test for definition path hashing.
