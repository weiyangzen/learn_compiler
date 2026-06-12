# Research: sources/rust/tests/ui/lto/auxiliary/lto-duplicate-symbols2.rs

## Purpose
Validates link-time-optimization configuration or cross-crate codegen behavior using Rust UI test directives. It is an auxiliary crate intended to be compiled or imported by another listed test rather than run alone. The harness expectations are mostly implicit in compile outcome and source-level attributes. The filename topic is `lto duplicate symbols2`, so the fixture should be read as a focused regression test rather than a reusable library module.

## Important APIs/Data Structures
functions `foo`. These items form the observable API/data surface for the UI harness and for any auxiliary crate consumers.

## Control Flow
As an auxiliary source, the primary flow is item definition and export for downstream tests. There is little dynamic control flow; the important behavior is in parsing, lint collection, type checking, or codegen of the declared items.

## Dependencies
only the standard prelude and compiler UI harness conventions visible in this file.

## Integration Points
UI test directives configure the compile mode and expected harness behavior. The file integrates as an auxiliary crate for one or more UI tests via `aux-build` or external-crate use. It integrates with codegen/linker paths, rlib/dylib handling, and LTO mode selection.

## Risks
The case may be sensitive to platform, linker, target-feature, or codegen-unit behavior.

## Test/Build Signals
directives: no-prefer-dynamic. no inline diagnostic annotations in this source.

## Source-Derived Notes
- The file is intentionally compact; its path, attributes, and compiletest directives carry most of the test intent.
