# Research: sources/rust/tests/rustdoc-js/doc-alias.js

## Purpose
Rustdoc search fixture for `doc-alias.js`, paired with local crate sources when present, checking search ranking, filtering, alias behavior, and type-signature matching.

## Important APIs/Data Structures
Top-level fixture constant is `EXPECTED`. Queries under test include `StructItem`, `StructFieldItem`, `StructMethodItem`, `ImplTraitItem`, `StructImplConstItem`, `ImplTraitFunction`, `EnumItem`, `VariantItem`, `EnumMethodItem`, `TypedefItem`, and additional queries. Expected-data fields include `others`. Named expected items include `Struct`, `field`, `method`, `ImplConstItem`, `function`, `Enum`, `Variant`, `Typedef`, `Trait`, `Target`, `AssociatedConst`, `Module`, and more items. Expected paths include `doc_alias`, `doc_alias::Struct`, `doc_alias::Enum`, `doc_alias::Trait`, `doc_alias::Union`.

## Control Flow
The search harness loads `EXPECTED`, executes the query against the generated rustdoc search index, and compares result groups such as `others`, `in_args`, and `returned`. There are 22 distinct query strings captured in the fixture.

## Dependencies
rustdoc-js harness plus generated search index for the fixture crate; `EXPECTED` object contract consumed by the JS search test runner.

## Integration Points
Integrates with the local rustdoc-js suite; same-basename `.rs` files or auxiliary crates provide indexed items when present. Connects to search ranking, alias expansion, path matching, type matching, and result grouping in the browser search implementation.

## Risks
Search fixtures are sensitive to result ordering, typo correction, alias ranking, crate filtering, and grouping semantics.

## Test/Build Signals
Source is 289 lines and declares `EXPECTED`. Harness success requires all 22 query expectation sets to match generated parser/search output.
