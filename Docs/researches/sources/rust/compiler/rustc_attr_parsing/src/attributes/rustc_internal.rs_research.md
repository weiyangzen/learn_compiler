# Research: sources/rust/compiler/rustc_attr_parsing/src/attributes/rustc_internal.rs

## Purpose
Parses a large set of rustc-internal attributes used for compiler tests, lang items, MIR/debug controls, query-dep-graph assertions, const/trait behavior, and special semantic markers.

## Important APIs/data structures
Key parsers include `LangParser`, `RustcMustImplementOneOfParser`, `RustcLegacyConstGenericsParser`, `RustcCguTestAttributeParser`, `RustcNeverTypeOptionsParser`, `RustcMirParser`, `RustcCleanParser`, `RustcIfThisChangedParser`, and many no-args marker parsers. Helper `parse_cgu_fields` validates codegen-unit test fields.

## Control flow
Simple markers use `NoArgsAttributeParser`. Structured parsers require list or name-value forms, validate keys, reject duplicates, and map string/identifier inputs into HIR attribute enums. Query-dep-graph attributes emit `AttributeRequiresOpt` unless `-Z query-dep-graph` is enabled. `RustcMirParser` maps list entries to MIR debug actions and validates file-name literals or graphviz format. `LangParser` maps string names through `LangItem::from_name`.

## Dependencies
Uses HIR lang items and internal attribute enums, AST literals, path buffers, integer parsing, session options, and diagnostics such as `UnknownLangItem`, `CguFieldsMissing`, and `AttributeRequiresOpt`.

## Integration points
Downstream compiler passes across resolution, type checking, MIR, codegen, query testing, and lang item collection consume these markers.

## Risks
This file has high blast radius because it centralizes many unrelated internal contracts. Several parsers allow all or broad targets because detailed validation lives in later passes.

## Test/build signals
Cover structured parser key/value validation, required fields, duplicate keys, query-dep-graph option requirements, lang item lookup failures, legacy const generic integer parsing, MIR option parsing, and representative no-args markers.
