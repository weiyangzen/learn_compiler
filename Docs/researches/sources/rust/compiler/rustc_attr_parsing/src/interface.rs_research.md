# Research: sources/rust/compiler/rustc_attr_parsing/src/interface.rs

## Purpose
This file is the public operational interface for attribute parsing. It exposes `AttributeParser`, limited/early parsing entry points, single-attribute parsing helpers, and the main routine that lowers AST attributes into HIR `Attribute` values.

## Important APIs/Data Structures
- `AttributeParser<'sess>` stores the session, features, registered tools, emission mode, and optional `parse_only` filter.
- `parse_limited`, `parse_limited_should_emit`, and `parse_limited_all` support pre-HIR parsing of selected attributes.
- `parse_single` and `parse_single_args` run a known parse function against one attribute or prebuilt arguments.
- `parse_attribute_list` is the main lowering loop.
- `EmitAttribute` wraps delayed lint diagnostic construction.

## Control Flow
`parse_attribute_list` iterates AST attributes, optionally filters by path, skips doc attributes when requested, preserves doc comments in order, handles early parsed attributes, dispatches known built-ins through `ATTRIBUTE_PARSERS`, checks safety and targets, and lowers unknown attributes as unparsed tool/lint attributes or drops them. After scanning, it finalizes early-parsed state and all parser state objects, then checks where-clause restrictions.

## Dependencies
The file depends on AST/HIR attribute types, `RegisteredTools`, feature flags, parser wrappers from `parser.rs`, parser registry/context types, early parsed state, safety and target checks, and rustc lint buffering APIs.

## Integration Points
AST lowering constructs `AttributeParser::new` and calls `parse_attribute_list`. Macro and feature parsing use the limited entry points before all parser dependencies are available. Unknown tool/lint attributes remain unparsed for later resolution, while built-ins become semantic `AttributeKind` values.

## Risks
Ordering is delicate for doc attributes: raw `#[doc = "..."]` is special-cased to preserve interleaving with `///` comments. Limited parsing must not be used for lint attributes because registered tools are absent. Unknown attribute dropping must stay consistent with macro expansion and derive-helper behavior. Finalizers depend on every parser invocation pushing the correct finalizer.

## Test/Build Signals
Signals include successful rustc bootstrap/check for AST lowering and extensive UI tests for attributes, doc ordering, early parsing, unsafe attributes, target validation, and unparsed tool/lint attributes. Limited parsing should be covered by feature and macro-call attribute tests.
