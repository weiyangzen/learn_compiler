# Research: sources/rust/tests/ui/autodiff/autodiff_illegal.rs

## Purpose
This diagnostic UI test exercises the experimental autodiff attribute surface and compiler validation in `sources/rust/tests/ui/autodiff/autodiff_illegal.rs`. It enables `autodiff`.

## Important APIs/Data Structures
Named items and implementation surfaces: `f1`, `f3`, `f4`, `f5`, `f6`, `dummy`, `f7`, `f8`, `f9`, `fn_exists`, `f10`, `f13`; plus 13 more.
Attributes and feature gates: `feature`, `autodiff_reverse`, `autodiff_forward`, `repr`.

## Control Flow
Observed control-flow and semantic triggers: `macros or macro expansion`, `generic/lifetime constraints`, `loops and control-flow exits`.
Inline diagnostics/signals: `^ ERROR Duplicated can not be used for this type`, `^^ ERROR expected 1 activities, but found 2`, `^^ ERROR expected 1 activities, but found 0`, `^^ ERROR Dual can not be used in Reverse Mode`, `^^ ERROR Duplicated can not be used in Forward Mode`, `^^ ERROR Duplicated can not be used for this type`, `^ ERROR autodiff must be applied to function`, `^^ ERROR attributes on expressions are experimental [E0658]`, `^^ ERROR autodiff must be applied to function`, `^ ERROR autodiff requires at least a name and mode`; plus 5 more.

## Dependencies
Imports and external crates: `std::autodiff::{autodiff_forward, autodiff_reverse}`.
Compile-test directives: `needs-enzyme`, `pretty-mode:expanded`, `pretty-compare-only`, `pp-exact:autodiff_illegal.pp`.

## Integration Points
This file connects to nightly feature gating, stderr diagnostic matching through inline annotations.

## Risks
Key maintenance risks: diagnostic wording and span churn can require fixture updates; attribute parser and validation changes can affect both acceptance and error recovery.

## Test/Build Signals
Signals visible from the source: 150 source lines; 0 `async` tokens; 0 `.await` tokens; 21 attribute lines; 18 inline diagnostic markers.
