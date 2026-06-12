# Research: sources/rust/src/tools/clippy/clippy_lints/src/attrs/mod.rs

## Purpose
This module declares and coordinates Clippy's attribute-related lints across early, post-expansion early, and late lint passes.

## Important APIs/Data Structures
It declares many lint constants, imports helper modules, and defines three pass structs: `Attributes` for late HIR checks, `EarlyAttributes` for pre-expansion-style attribute checks, and `PostExpansionEarlyAttributes` for post-expansion AST checks. `Attributes` stores `Msrv`; the early passes store `MsrvStack`.

## Control Flow
`Attributes` checks HIR items, impl items, and trait items for `inline(always)` and `repr(packed)` issues after relevance filtering. `EarlyAttributes` checks each attribute for deprecated cfg forms and non-minimal cfg. `PostExpansionEarlyAttributes` checks command-line restriction group usage at crate level, per-attribute allow/expect/reason/deprecated/should_panic/ignore rules, and per-item useless, mixed-style, and duplicate attributes.

## Dependencies
It depends on `clippy_config`, Clippy diagnostics and MSRV helpers, rustc AST/HIR attributes and item APIs, rustc lint pass traits, symbols, and sibling helper modules.

## Integration Points
This is the registration and dispatch hub for the `attrs` lint family. Other Clippy registration code instantiates these pass structs with configuration.

## Risks
The module coordinates checks across different compiler phases, so moving a helper to the wrong phase can lose information or lint generated code. MSRV gates must be applied consistently. Attribute parsing is sensitive to rustc AST/HIR changes.

## Test/Build Signals
The best validation is broad UI coverage for every declared lint and for phase-specific behavior: pre-expansion cfg checks, post-expansion duplicated/useless checks, and late HIR inline/repr checks.
