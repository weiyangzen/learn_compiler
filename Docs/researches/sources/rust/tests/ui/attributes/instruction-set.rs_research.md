# Research: sources/rust/tests/ui/attributes/instruction-set.rs

## Purpose
This diagnostic UI test exercises attribute parsing, placement, validation, expansion, or diagnostics in `sources/rust/tests/ui/attributes/instruction-set.rs`. It enables `no_core, lang_items`.

## Important APIs/Data Structures
Named items and implementation surfaces: `foo`, `bar`, `bazz`, `bazzer`, `all_instruction_set_cases`, `fooest`, `bazziest`, `get_context`, `Fooer`, `ResumeTy`, `Context`, `Pin`; plus 8 more.
Attributes and feature gates: `crate_type`, `feature`, `no_core`, `instruction_set`, `lang`.

## Control Flow
Observed control-flow and semantic triggers: `async blocks or closures`, `manual `Future::poll` or polling helpers`, `trait implementations`, `generic/lifetime constraints`, `unsafe operations or unsafe attributes`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR malformed `instruction_set` attribute input [E0539]`, `^ ERROR expected identifier, found `<eof>``.

## Dependencies
Imports and external crates: `minicore::*`, `minicore`.
Compile-test directives: `add-minicore`, `compile-flags: --target armv5te-none-eabi`, `needs-llvm-components: arm`, `ignore-backends: gcc`, `edition: 2024`.

## Integration Points
This file connects to cross-crate linkage through `extern crate`, edition-specific parser or lint behavior, nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; async lowering changes can alter captured state, auto traits, or future layout; trait solver and opaque type normalization behavior is part of the covered surface; attribute parser and validation changes can affect both acceptance and error recovery; unsafe checking and edition-sensitive unsafe-attribute rules are relevant.

## Test/Build Signals
Signals visible from the source: 111 source lines; 2 `async` tokens; 0 `.await` tokens; 22 attribute lines; 3 inline diagnostic markers.
