# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/assists.rs

## Purpose

This file defines shared assist data types for rust-analyzer. The actual assist implementations live downstream, but this low-level crate owns the common representation so `ide_assists` and `ide_diagnostics` can compile independently while sharing the same source-change and fix-it model.

## Important APIs and Data Structures

- `Assist`: the central assist record. It stores an `AssistId`, UI `Label`, optional `GroupLabel`, target `TextRange`, optional lazy `SourceChange`, and optional post-apply `Command`.
- `Command`: post-application editor actions, currently `TriggerParameterHints` and `Rename`.
- `AssistKind`: classifies assists as `QuickFix`, `Generate`, `Refactor`, `RefactorExtract`, `RefactorInline`, or `RefactorRewrite`.
- `AssistKind::contains`: implements coarse-to-specific filtering. `Generate` contains all generate assists because it only has one concrete category, and `Refactor` contains the extract, inline, and rewrite subkinds.
- `AssistKind::name` and `FromStr for AssistKind`: stable string conversion used for protocol or configuration boundaries.
- `AssistId(pub &'static str, pub AssistKind, pub Option<usize>)`: stable internal identifier plus kind and optional subtype for assist variants sharing one id string.
- `AssistId` constructors: `quick_fix`, `generate`, `refactor`, `refactor_extract`, `refactor_inline`, and `refactor_rewrite`.
- `AssistResolveStrategy`: controls whether source changes are calculated for no assists, all assists, or one specific assist.
- `SingleResolve`: owned-string counterpart to `AssistId` for dynamic resolve requests.
- `GroupLabel`: display grouping wrapper.
- `ExprFillDefaultMode`: enum for expression placeholder strategy, with `Todo` as the default and alternatives `Default` and `Underscore`.

## Control Flow

Assist production can create lightweight `Assist` values without computing `source_change`, because the actual edit can be expensive. The caller decides an `AssistResolveStrategy`; `should_resolve` checks each `AssistId` and determines whether the implementation should fill in `source_change`.

String parsing for assist kinds uses a direct match over known names and returns a descriptive error for unknown values. Kind containment first checks exact equality, then recognizes parent categories that cover subcategories.

## Dependencies

- Uses `syntax::TextRange` to locate the target span used for sorting and display specificity.
- Uses `crate::label::Label` for user-facing labels.
- Uses `crate::source_change::SourceChange` as the edit payload shared by diagnostics and assists.
- Uses `std::str::FromStr` for parsing `AssistKind`.

## Integration Points

These types form the contract between assist providers, diagnostics that expose fixes, and protocol code that displays or resolves assists. The lazy `source_change` field is especially important for lightbulb workflows: the UI can list actions without forcing every edit calculation, then request resolution for all or one selected assist. `Command` gives protocol layers enough information to trigger editor behavior after the textual edit is applied.

## Risks

- `AssistId` stores the id string as `&'static str`, so dynamic resolution must use `SingleResolve`. Incorrect conversion between the two can make single-assist resolution fail.
- `AssistKind::contains` treats `Generate` as a broad category only because there are no generate subkinds. If subkinds are added later, this logic may need a more explicit hierarchy.
- `AssistResolveStrategy::Single` requires id, kind, and subtype to match exactly. Missing or unstable subtypes can prevent edit resolution.
- `source_change` being optional means downstream code must distinguish unresolved assists from assists with no edit payload.

## Test and Build Signals

This file has no local unit tests, but it is compile-tested through assist, diagnostic, and protocol crates. Useful test signals include parsing every public `AssistKind::name`, verifying parent-kind filters, ensuring single resolve matches subtype-aware ids, and checking that diagnostics can reuse the same `Assist` and `SourceChange` representation without depending on `ide_assists`.
