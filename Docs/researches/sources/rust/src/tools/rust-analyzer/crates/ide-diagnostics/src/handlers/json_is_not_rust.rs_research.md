# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/json_is_not_rust.rs

## Purpose
This file detects JSON objects placed where Rust items are expected and offers an assist to convert the JSON sample into Rust struct definitions.

## Important APIs/Data Structures
`json_in_items` scans syntax nodes and appends diagnostics. `State` accumulates generated struct text, tracks whether serde derives should be emitted, and de-duplicates generated names. Helpers include `generate_new_name`, `serde_derive`, `build_struct`, and `type_of`.

## Control Flow
The handler only proceeds for syntax error nodes bounded by braces. It parses the node text as a JSON object, finds an import insertion scope, deletes the JSON range, builds nested structs from sorted object keys, inserts generated text, and attaches a `convert_json_to_struct` fix. During fix construction it resolves `serde::Serialize` and `serde::Deserialize`, checks whether short names are already in scope, and inserts imports when needed.

## Dependencies
It depends on `serde_json`, `itertools`, `stdx`, HIR semantic path resolution, `ide_db` imports/source-change/text-edit helpers, syntax `make` constructors, and diagnostic config options for import style and path preferences.

## Integration Points
This is both a diagnostic and code-generation assist. It integrates syntax-error handling, semantic scope lookup, import insertion, generated AST/text, and `SourceChangeBuilder`.

## Risks
Type inference from JSON samples is heuristic: null becomes `()`, integers become `i64`, non-integer numbers become `f64`, arrays use the first element, and empty arrays use `_`. Generated field names may need raw identifiers, and struct names are numbered by occurrence rather than structural reuse. Import insertion depends on serde traits being resolvable in the current project.

## Test/Build Signals
Tests cover simple diagnostics, primitive type generation, nested structs, naming collisions, arrays, and fix/no-fix behavior with diagnostic configuration.
