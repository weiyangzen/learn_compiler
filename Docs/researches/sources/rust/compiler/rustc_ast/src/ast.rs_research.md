# Research: sources/rust/compiler/rustc_ast/src/ast.rs

## Purpose

`ast.rs` is the central syntax data model for the `rustc_ast` crate. It defines the parsed Rust abstract syntax tree before HIR lowering: crate roots, items, statements, expressions, patterns, types, generics, attributes, literals, inline assembly, macro calls, function signatures, and helper enums that preserve syntax-level distinctions needed by diagnostics, pretty printing, macro expansion, and later compiler phases.

## Important APIs and Data Structures

- Name and path modeling: `Label`, `Lifetime`, `Path`, `PathSegment`, `GenericArgs`, `GenericArg`, `AngleBracketedArgs`, `ParenthesizedArgs`, and path joining helpers `join_path_syms` / `join_path_idents`.
- Generic and bound structures: `Generics`, `GenericParam`, `WhereClause`, `WherePredicate`, `GenericBound`, `PolyTraitRef`, `TraitRef`, `TraitBoundModifiers`, and bound modifier enums.
- Core AST nodes: `Crate`, `Item<K = ItemKind>`, `AssocItem`, `ForeignItem`, `Stmt`, `Local`, `Block`, `Expr`, `Pat`, `Ty`, and many child node structs.
- Core variants: `ItemKind`, `AssocItemKind`, `ForeignItemKind`, `StmtKind`, `ExprKind`, `PatKind`, `TyKind`, and `VariantData`.
- Syntax metadata: `AttrVec`, `Attribute`, `AttrKind`, `AttrItem`, `AttrItemKind`, `EarlyParsedAttribute`, `Visibility`, `VisibilityKind`, `NodeId`, spans, and token stream fields.
- Literal and macro support: `LitKind`, `MetaItemLit`, `StrLit`, `MacCall`, `DelimArgs`, `MacroDef`, `AttrArgs`, and format argument exports from `format.rs`.
- Function and item helpers: `FnSig`, `FnDecl`, `FnHeader`, `Fn`, `Param`, `SelfKind`, `Extern`, `Safety`, `Const`, `CoroutineKind`, `Defaultness`, `Impl`, `Trait`, `TyAlias`, `ConstItem`, and `StaticItem`.
- Inline assembly support: `InlineAsm`, `InlineAsmOperand`, `InlineAsmTemplatePiece`, `InlineAsmOptions`, `AsmMacro`, and related register/symbol types.

## Control Flow

Most of the file is declarative, but several methods encode AST-local behavior. Path and generic helpers compute spans, compare single-segment paths to symbols, and identify trivial const-arg candidates. Pattern methods walk nested patterns, convert some patterns to diagnostic type guesses, strip refs, detect never/rest patterns, and build diagnostic descriptions. Expression methods unwrap simple blocks, detect optional braced macro calls, convert expression syntax to type syntax for diagnostics, calculate precedence, and classify approximate patterns. Type methods peel pointer/reference wrappers, detect inferred and scalar-looking types, and clone with stack protection for deep types. Item, associated-item, and foreign-item methods provide identifiers, descriptions, defaultness, conversions, and optional generic access.

## Dependencies

The file depends heavily on `rustc_span` for identifiers, symbols, spans, keywords, and attribute IDs; `rustc_ast_ir` for primitive type and mutability enums; `rustc_macros` derives such as `Encodable`, `Decodable`, `StableHash`, and `Walkable`; `thin_vec` for compact AST lists; and `rustc_data_structures` for stable hashing, packed integers, stack protection, and tagged pointers. It also imports local token, tokenstream, format, parser utility, visit context, attr cfg, and node-id definitions.

## Integration Points

`lib.rs` publicly re-exports this module, making these types the crate's main API. `ast_traits.rs`, `attr/mod.rs`, `mut_visit.rs`, and visitor infrastructure attach generic behavior to these nodes. Parser and macro expansion code populate `tokens`, `attrs`, `NodeId`, and placeholder fields; resolver and HIR lowering later rely on path, item, trait, const, async/gen, EII, and associated-item metadata. Pretty printing and diagnostics depend on span-preserving variants such as `Paren`, `Default`, `Recovered`, `AttrStyle`, and `InlineAsmTemplatePiece`.

## Risks

The AST shape is size-sensitive and unstable: adding fields or enum variants can affect memory layout, serialized forms, visitor generation, pretty printing, macro stringification tests, and lowering assumptions. Many helper methods intentionally use syntactic approximations, for example scalar type detection by symbol equality and type reparsing for diagnostics, so consumers must not treat them as resolved semantic facts. `NodeId` handling is delicate: dummy and placeholder IDs must be renumbered before later phases, and cloning statement IDs is explicitly guarded in mutation visitors. Token fields may be absent for some nodes, so procedural macro and pretty-printing consumers need to handle missing token streams correctly.

## Test and Build Signals

The file contains compile-time size assertions for hot AST nodes on 64-bit targets. Comments identify stringify tests that must be updated when variants are added for patterns, statements, expressions, types, and items. Derives for encoding, decoding, stable hashing, and walkability provide build-time coverage that all fields remain compatible with compiler serialization and traversal infrastructure. A practical validation path is building `rustc_ast` and running parser, macro expansion, pretty-printer/stringify, UI diagnostics, and HIR lowering tests that exercise changed node variants or helper methods.
