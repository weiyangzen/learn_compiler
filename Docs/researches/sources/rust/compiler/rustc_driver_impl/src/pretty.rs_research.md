# Research: sources/rust/compiler/rustc_driver_impl/src/pretty.rs

## Purpose

`pretty.rs` implements rustc pretty-printing modes for source, AST, HIR, MIR, Stable MIR, and THIR, plus `--emit=mir` output.

## Important APIs/Data Structures

Important annotation types are `AstNoAnn`, `AstIdentifiedAnn`, `HirIdentifiedAnn`, `AstHygieneAnn`, and `HirTypedAnn`. `PrintExtra` distinguishes after-parsing AST access from modes requiring `TyCtxt`. Public functions are `print` and `emit_mir`.

## Control Flow

`print` optionally runs analysis for modes that require it, loads original source from the session source map, selects behavior by `PpMode`, invokes AST/HIR pretty printers with appropriate annotations, or emits MIR/THIR/Stable MIR text. The resulting string is written to the configured output file or stdout. `emit_mir` writes MIR to stdout or a real output path and emits artifact notifications when requested.

## Dependencies

The module depends on AST/HIR pretty-printer crates, MIR pretty and graphviz writers, THIR print helpers, Stable MIR pretty output, `TyCtxt`, session config types, `FileName`, and `tracing`.

## Integration Points

`rustc_driver_impl::run_compiler` calls `pretty::print` for `-Zunpretty`/pretty modes and `pretty::emit_mir` when MIR output is requested. It bridges parsed AST-only phases and type-context-dependent phases.

## Risks

Some modes require analysis or typeck; calling them with `PrintExtra::AfterParsing` would bug. Source extraction expects the input source file to be available in the source map. Output behavior must honor rustc's configured output path and not interfere with other artifact notifications.

## Test/Build Signals

Tests should cover each pretty mode, output-to-file and stdout, typed HIR requiring typeck, expanded AST/HIR paths, MIR emission, and invalid/erroring crates. Build signals include API compatibility with pretty-printer and MIR/THIR crates.
