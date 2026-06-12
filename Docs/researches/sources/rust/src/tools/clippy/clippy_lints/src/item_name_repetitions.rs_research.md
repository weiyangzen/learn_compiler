# Research: sources/rust/src/tools/clippy/clippy_lints/src/item_name_repetitions.rs

## Purpose
This file implements the `ItemNameRepetitions` late lint pass for four naming lints: enum variants repeating the enum name or a shared affix, module inception, public items repeating their containing module name, and struct fields repeating the struct name or a shared affix. The pass is style-oriented but also observes configuration intended to avoid public API churn.

## Important APIs/Data Structures
The main data structure is `ItemNameRepetitions`, which stores a stack of `ModInfo`, threshold configuration, API-breaking controls, exact-repetition behavior, private module-inception policy, and configured allowed prefixes. `ModInfo` records module name, camel-case name, public visibility, and body nesting depth. Helpers use Clippy string utilities such as `camel_case_split`, `to_camel_case`, `to_snake_case`, and prefix/suffix match counters.

## Control Flow
`check_item` dispatches by item kind. Modules are compared with the current module stack and then pushed; `check_item_post` pops them. Bodies increment/decrement `in_body_count` so local modules inside function bodies do not look like parent modules. Enums run per-variant start/end checks and a common-affix check. Structs run struct-name repetition and common-affix checks. Public item repetition is evaluated against the current public module context, while imports and private contexts are filtered to avoid misleading diagnostics.

## Dependencies
The pass depends on HIR item/variant/field structures, effective visibility, macro/proc-macro filtering, and Clippy string utilities. It emits diagnostics through `span_lint`, `span_lint_hir`, and `span_lint_and_help`.

## Integration Points
`lib.rs` declares `mod item_name_repetitions;` and registers `ItemNameRepetitions::new(conf)` as a late lint pass. Runtime behavior depends on `Conf` fields for enum/struct thresholds, public API avoidance, exact repetition, private module inception, and allowed prefixes.

## Risks
False positives are possible around intentional domain prefixes, tuple variants that mirror wrapped type paths, public API naming stability, and macro-generated identifiers. The implementation mitigates these with thresholds, visibility checks, syntax-context checks, proc-macro filtering, and allowed prefixes.

## Test/Build Signals
Useful tests should cover enum prefix/suffix detection, struct common affixes, bool-field exemption, public API suppression, macro hygiene, module inception in and out of bodies, and configured thresholds/prefixes. Build signals are normal Clippy lint registration and HIR traversal compilation.
