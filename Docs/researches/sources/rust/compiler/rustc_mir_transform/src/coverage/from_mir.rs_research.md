# Research: sources/rust/compiler/rustc_mir_transform/src/coverage/from_mir.rs

## Purpose

`from_mir.rs` extracts a first, MIR-derived set of source spans for coverage. It walks the coverage graph, looks at the MIR statements and terminators inside each `BasicCoverageBlock`, filters out spans that are known to be misleading, and returns `RawSpanFromMir` records for later expansion-tree and span-refinement work.

## Important APIs and Data Structures

- `RawSpanFromMir` stores a raw, not-yet-unexpanded `Span` and its associated `BasicCoverageBlock`.
- `extract_raw_spans_from_mir(mir_body, graph)` is the file's main API.
- `filtered_statement_span()` accepts assignment, intrinsic, selected fake-read, span-marker coverage, discriminant, place-mention, and ascribe-user-type statement spans.
- `filtered_terminator_span()` accepts calls, tail calls, returns, yields, unwind terminators, coroutine drops, false unwinds, and inline asm spans, with a special narrowing rule for call function constants.

## Control Flow

The extractor iterates only over BCBs that exist in `CoverageGraph`. For each MIR basic block in a BCB, it filters statement spans and the block terminator span, wrapping accepted spans with the current BCB. Statement filtering rejects storage markers, nops, const-eval counters, backward-incompatible drop hints, guard-binding fake reads, branch block markers, and panics if a virtual counter is already present before instrumentation. Terminator filtering rejects spans that often cover non-executed source regions, especially `SwitchInt`, `Assert`, `Drop`, `Goto`, false edges, and unreachable terminators.

## Dependencies

The code depends on `rustc_middle::mir` statement and terminator definitions, `rustc_middle::mir::coverage::CoverageKind`, `rustc_span::Span`, and the local coverage graph types. It also uses `rustc_middle::bug` to enforce the invariant that virtual coverage counters are not present yet.

## Integration Points

The raw spans are consumed indirectly by the coverage expansion/span pipeline. `CoverageGraph` supplies the BCB-to-basic-block grouping so later `MappingKind::Code` records can refer to BCBs instead of MIR basic blocks. `CoverageKind::SpanMarker` is deliberately accepted because other coverage machinery injects it to provide explicit span anchors.

## Risks

The filtering policy is heuristic because MIR spans are not designed as exact coverage regions. Over-accepting terminator spans can make coverage include code that did not execute, while over-filtering can leave holes. The call-span narrowing relies on `span.contains(constant.span)` and could miss useful call-chain detail if spans change. The guard-binding fake-read special case documents a known MIR span inconsistency, so changes in MIR span generation can invalidate the assumption.

## Test and Build Signals

Useful signals are coverage tests involving match guards, call chains, span markers, branch markers, and functions with returns/yields/inline asm. A build failure or ICE from the virtual-counter `bug!` indicates the pass ordering invariant has been violated. Coverage map diffs should show raw spans being refined later rather than directly emitted from this file.
