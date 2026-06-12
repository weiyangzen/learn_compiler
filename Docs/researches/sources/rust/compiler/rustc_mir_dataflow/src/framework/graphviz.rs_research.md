# Research: sources/rust/compiler/rustc_mir_dataflow/src/framework/graphviz.rs

## Purpose

`graphviz.rs` renders dataflow results as DOT graphs for debugging MIR analyses. It combines MIR statements, control-flow edges, full states, and state diffs into HTML-like Graphviz node labels.

## Important APIs and Data Structures

- `write_graphviz_results` writes a DOT file when requested by compiler options or `#[rustc_mir]` attributes.
- `RustcMirAttrs` parses `BorrowckGraphvizPostflow` and `BorrowckGraphvizFormat`.
- `OutputStyle::{AfterOnly, BeforeAndAfter}` controls state columns.
- `Formatter` implements `rustc_graphviz::Labeller` and `GraphWalk`.
- `BlockFormatter` writes per-block tables.
- `StateDiffCollector` implements `ResultsVisitor` to collect before/after diffs.
- `diff_pretty` converts `DebugWithContext` diffs into colored Graphviz HTML.

## Control Flow

`write_graphviz_results` resolves an output file, chooses an output style, renders a `Formatter`, and writes the DOT buffer. `Formatter` exposes reachable MIR basic blocks as graph nodes and terminator successors as edges. Each node uses `StateDiffCollector::run` to visit dataflow states, then `BlockFormatter` seeks through the block with `ResultsCursor`, writes a start-state row, a row for each statement and terminator, an end-state row when useful, and extra rows for successful call/yield/inline-asm return effects.

## Dependencies

The file depends on `rustc_graphviz`, MIR graph/dumper utilities, `TyCtxt`, HIR `rustc_mir` attributes, `regex`, `OnceLock`, `ResultsCursor`, `ResultsVisitor`, `DebugWithContext`, and terminator edge metadata.

## Integration Points

`Analysis::iterate_to_fixpoint` calls `write_graphviz_results` when `-Z dump-mir-dataflow` is enabled. Attribute parsing lets tests or developers request specific postflow paths and two-phase before/after formatting.

## Risks

The output path logic must avoid collisions when an analysis runs multiple times; `pass_name` disambiguates dumps. Diff coloring depends on the unit-separator marker protocol from `fmt.rs`. Edge-specific effects are shown as node rows and not true edge labels, with a FIXME noting incomplete support for backward and `SwitchInt` edge effects.

## Test and Build Signals

Useful signals are successful DOT creation under `-Z dump-mir-dataflow`, valid Graphviz rendering, reachable-only node output, readable state diffs, and no panics from cursor seeks or diff collection. Attribute-driven MIR tests exercise output path and format selection.
