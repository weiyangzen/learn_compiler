# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/add_explicit_enum_discriminant.rs

## Purpose
This handler adds explicit discriminant expressions to enum variants that do not already have them. It preserves the most recently observed integer literal radix so newly inserted values match nearby style.

## Important APIs/Data Structures
`add_explicit_enum_discriminant` is the handler. `add_variant_discriminant` evaluates each variant and inserts a formatted discriminant. `expr_radix` extracts `Radix` from integer literals. The edit uses `SourceChangeBuilder` directly.

## Control Flow
The handler resolves the enum AST node to HIR and rejects data-carrying enums unless they have a primitive repr, because otherwise stable discriminants are unavailable. It rejects empty/all-explicit variant lists. During edit construction it iterates variants, updates radix when an explicit discriminant is found, and inserts ` = <value>` after variants lacking one. Values are formatted in binary, octal, decimal, or hexadecimal with group separators.

## Dependencies
It depends on HIR `Semantics`, `ide_db::RootDatabase`, assist IDs/source-change builder, syntax AST enum/literal/radix APIs, and local `utils::add_group_separators`.

## Integration Points
The assist registers `AssistId::refactor_rewrite("add_explicit_enum_discriminant")`. It relies on HIR enum layout/evaluation APIs and writes textual insertions to the current file.

## Risks
Evaluation failures silently skip individual variants. Radix style is stateful across variants, so mixed-style enums may produce surprising but intentional formatting. Data-carrying enum handling depends on `repr` detection and discriminant stability rules.

## Test/Build Signals
Local tests cover non-data enums, primitive repr data-carrying enums, non-applicability for unsupported data-carrying enums, radix preservation, all-explicit enums, and empty enums.
