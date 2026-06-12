# Research: sources/rust/src/tools/rust-analyzer/crates/hir-expand/src/lib.rs

## Purpose

This is the crate root and main public model for rust-analyzer macro expansion. It defines macro definition IDs, macro call IDs, macro file IDs, expansion errors, expansion mapping utilities, and the `ExpandTo` classification used to parse token-tree expansion output as items, statements, expressions, patterns, or types.

## Important APIs/Data Structures

- `Intern` and `Lookup` are small traits used with `impl_intern_lookup!` to connect salsa interned IDs with loc structs.
- `ExpandResult<T>` aliases `mbe::ValueResult<T, ExpandError>`.
- `ExpandError`, `ExpandErrorKind`, and `RenderedExpandError` normalize declarative, builtin, and proc-macro expansion errors for diagnostics.
- `MacroDefId` identifies a macro definition by crate, edition, kind, and special flags such as `local_inner` and `allow_internal_unsafe`.
- `MacroDefKind` distinguishes declarative, builtin function-like, builtin attr, builtin derive, eager builtin, and procedural macro definitions.
- `MacroCallLoc`, `MacroCallKind`, and `MacroCallId` identify an invocation and intern it through salsa.
- `AttrMacroAttrIds` stores one or many active attribute IDs, with `invoc_attr()` returning the attribute that invoked the current macro.
- `HirFileId` unifies real editioned files and macro expansion files.
- `ExpansionInfo` packages expanded syntax, invocation input syntax, expansion span map, argument span map, and call location.
- `ExpandTo` describes how a macro call site's token-tree output should be parsed.

## Control Flow

Macro definitions create calls through `MacroDefId::make_call`, which interns a `MacroCallLoc`. A `MacroCallId` can then report its parent, expansion level, macro kind, eager argument, call syntax, and expansion information. `ExpansionInfo::new` obtains the invocation argument node, fetches the argument span map, parses the macro expansion through the database, and stores the resulting syntax node plus expansion span map.

Range mapping flows through the expansion span map. `map_range_down` and `map_range_down_exact` find expanded tokens whose spans match or contain an input span. `map_range_up_once` maps a token range in an expansion back to either a real file range or ranges inside a macro argument. The free functions `map_node_range_up`, `map_node_range_up_rooted`, and `span_for_offset` are lower-level helpers over `ExpansionSpanMap`.

`ExpandTo::from_call_site` inspects the syntax parent of an `ast::MacroCall` and classifies the expected output. It special-cases macro expressions in statement contexts and otherwise maps syntax kinds to item, statement, pattern, type, or expression expansion.

## Dependencies

The file depends on `base_db` for crates and editioned files, `span` for spans and syntax contexts, `syntax` for AST nodes/tokens/ranges, `mbe` for declarative macro expansion results, `salsa` for interned IDs, and local modules such as `builtin`, `db`, `files`, `mod_path`, `proc_macro`, and `span_map`.

## Integration Points

`hir-expand` exports modules and core IDs used by higher layers such as name resolution, HIR lowering, diagnostics, semantic highlighting, and navigation. `HirFileId` is the central file abstraction for code that must work equally on real source and macro-generated syntax. `ExpansionInfo` is the integration point for IDE features that need to map between expanded code and source code. `MacroDefKind` integrates builtin expanders and procedural macro handles behind the same call-location model.

## Risks

Span mapping can be lossy: mapping up can fail if spans in a range have different anchors or syntax contexts, and mapping down performs linear searches over span-map entries. Attribute macro handling is still conservative for statement and expression attributes. `MacroCallId` interned locs can retain eager macro token trees, so churn in token trees has memory/incrementality risk. Diagnostic rendering for missing proc-macro expanders depends on the proc-macro map containing an error entry.

## Test/Build Signals

There are no tests in this file, but the relevant signals are crate compilation, macro expansion tests, proc-macro diagnostic tests, include/eager macro tests, and IDE span-mapping tests. Regressions often surface as wrong expansion parse kind, missing macro expansion diagnostics, broken navigation from expanded syntax to source, or incorrect handling of nested macro file parents.
