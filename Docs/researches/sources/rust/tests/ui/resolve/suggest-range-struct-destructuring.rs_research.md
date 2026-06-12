# Research: sources/rust/tests/ui/resolve/suggest-range-struct-destructuring.rs

## Purpose
This negative UI test covers Rust name resolution for `suggest range struct destructuring`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `test_range`, fn `test_inclusive`, fn `test_from`, fn `test_to`, fn `test_to_inclusive`, fn `test_path`, fn `main`. Main semantic features: associated types/projections, name resolution and imports. The source is small and purpose-built: 40 physical lines, 33 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 9 inline diagnostic marker lines. Representative code fragments: `use std::ops::{Range, RangeFrom, RangeInclusive, RangeTo, RangeToInclusive};`; `fn test_range(r: Range<u32>) {`; `let start..end = r;`; `}`; `fn test_inclusive(r: RangeInclusive<u32>) {`; `let start..=end = r;`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `use std::ops::{Range, RangeFrom, RangeInclusive, RangeTo, RangeToInclusive}`, `mod my {`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/suggest-range-struct-destructuring.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 3 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR cannot find value start`; `ERROR cannot find value end`; `ERROR cannot find value MISSING`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
