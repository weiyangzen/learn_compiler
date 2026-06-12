# Research: sources/rust/compiler/rustc_borrowck/src/polonius/dump.rs

## Purpose
This file emits debugging dumps for `-Zdump-mir=polonius` when `-Zpolonius=next` is enabled. It combines NLL MIR annotations with localized Polonius constraints and writes an HTML file containing Mermaid visualizations of the Polonius constraint graph, CFG, NLL region graph, and NLL SCC graph.

## Important APIs/Data Structures
- `dump_polonius_mir` is the entry point called from `lib.rs`.
- `LocalizedOutlivesConstraint` records a rendered edge from one localized node to another.
- `LocalizedOutlivesConstraintCollector` implements `LocalizedConstraintGraphVisitor`.
- `emit_polonius_dump` writes HTML sections and Mermaid graphs.
- `emit_polonius_mir` extends regular NLL MIR dump output with localized constraints.
- Helper emitters render CFG, NLL regions, NLL SCCs, and localized Polonius graph.

## Control Flow
The entry point exits unless Polonius next is enabled and a `MirDumper` exists. It requires a `PoloniusContext`, traverses its graph if present to collect discovered localized edges, and installs `emit_polonius_mir` as extra data for MIR dumping. It currently writes the HTML dump file but does not call `dump_mir` for the regular textual dump in the shown body; the HTML includes an escaped MIR dump through `emit_html_mir`.

## Dependencies
The file depends on `MirDumper`, `PrettyPrintMirOptions`, `RegionInferenceContext`, `BorrowSet`, `LivenessValues`, localized graph visitor traits, NLL `emit_nll_mir`, and Mermaid-compatible string output. It uses `MirIncludeSpans` to decide whether extra comments should be included.

## Integration Points
Called from `borrowck_check_region_constraints` after NLL dumping. It reuses the stored `PoloniusContext::graph`, region liveness, universal-region information, and borrow set produced during region computation. Dump output supports debugging and test blessing for the new Polonius implementation.

## Risks
Output formatting is fragile for tests and browser rendering. Mermaid node identifiers must be sanitized from MIR locations. Large graphs can exceed Mermaid defaults, so `maxEdges` is set from edge count. HTML escaping is manual but covers the critical characters. Because graph traversal is repeated for dumping, very large bodies can pay extra cost.

## Test/Build Signals
Signals include `-Zdump-mir=polonius` dump tests and manual inspection of generated HTML. Build failures can arise from MIR terminator edge API changes, region inference API changes, or localized graph visitor signature changes.
