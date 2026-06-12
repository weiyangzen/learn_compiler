# Research: sources/rust/tests/ui/resolve/prelude-order.rs

## Purpose
This negative UI test covers Rust name resolution for `prelude order`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: type `or`, fn `t1`, fn `t2`, fn `t3`, fn `e1`, fn `e2`, fn `m1`, fn `m2`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 90 physical lines, 71 nonblank lines, 11 attribute/directive-style Rust attribute lines, and 5 inline diagnostic marker lines. Representative code fragments: `/* There are 5 preludes and 3 namespaces. Test the order in which they are resolved.`; `* See https:`; `*`; `* Macros cannot be in the type or value namespace.`; `* Tools and extern crates cannot be in the macro or value namespace.`; `*`.

## Control Flow
Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. Visible imports/modules/auxiliary hooks: `extern crate macro_helpers as type_ns`, `extern crate macro_helpers as usize`, `extern crate macro_helpers as Option`, `extern crate macro_helpers as _`.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/prelude-order.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. The file has 4 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ proc-macro:macro_helpers.rs; @ compile-flags: --crate-type=lib; @ ignore-backends: gcc; #![feature(register_tool)]. Expected diagnostics include: `ERROR cannot find inner in type_ns`; `ERROR cannot find inner in usize`; `ERROR: expected type, found crate`; `ERROR mismatched types`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
