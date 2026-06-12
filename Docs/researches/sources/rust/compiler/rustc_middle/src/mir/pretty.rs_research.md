# Research: sources/rust/compiler/rustc_middle/src/mir/pretty.rs

## Purpose

`pretty.rs` renders MIR bodies, statements, terminators, places, constants, and allocations into human-readable text and optional graphviz output. It backs whole-crate MIR output, `-Z dump-mir`, extra pass-specific annotations, and allocation hex dumps used for debugging constants.

## Important APIs and Data Structures

- `PassWhere` identifies insertion points for pass-specific extra dump data.
- `PrettyPrintMirOptions` captures CLI-controlled formatting such as span comments.
- `MirDumper` gates dump creation on `-Z dump-mir`, computes dump filenames, and writes MIR or graphviz files.
- `write_mir_pretty` writes a crate-level human-readable MIR dump.
- `MirWriter` performs actual MIR function rendering.
- `write_allocations`, `display_allocation`, `RenderAllocation`, and `write_allocation_bytes` collect and render allocation data.
- Debug/Display implementations for MIR nodes define textual forms for statements, terminators, rvalues, operands, const operands, debug info, and places.

## Control Flow

Dumping starts with `MirDumper::new`, which matches CLI filters against pass names or item paths. `dump_mir` creates a `.mir` file and optionally a `.dot` graphviz file. `dump_mir_to_writer` writes a header, coroutine layout, user type annotations, and then delegates to `MirWriter`.

`MirWriter::write_mir_fn` writes the signature, scope tree, coverage data, each basic block, and trailing allocations. Basic-block rendering emits debug info, statements, terminators, source comments, and optional visitor-collected extra comments. Formatting for terminators is split into a head plus successor labels so textual and graphviz representations can share semantics.

Allocation printing first visits constants in a body to collect referenced `AllocId`s, then recursively follows provenance pointers inside allocations. Allocation bytes are rendered like a hex editor, with initialized bytes, uninitialized bytes, and pointer provenance fragments displayed distinctly.

## Dependencies

The file depends on filesystem and formatting APIs, `rustc_abi::Size`, inline-asm template formatting, tracing, `PrettyPrinter`, MIR graphviz output, MIR visitor traversal, all core MIR types, and interpret allocation/provenance helpers such as `GlobalAlloc`, `ConstAllocation`, `Allocation`, `Pointer`, `alloc_range`, and `read_target_uint`.

## Integration Points

MIR passes use `MirDumper` to dump pass-local state. `mir::mod.rs` re-exports `MirDumper`, `PassWhere`, `display_allocation`, and `write_mir_pretty`. Diagnostics and tests rely on these debug formats for expected MIR output. Allocation rendering integrates with `TyCtxt::try_get_global_alloc`, static initializer evaluation, and constant pretty-printing through `pretty_print_const_value_tcx`.

## Risks

The output format is explicitly human-oriented but heavily used by UI tests, so changes can cause widespread expectation churn. Dump filename generation avoids triggering `type_of` in sensitive contexts; changing path formatting can reintroduce query cycles. Allocation rendering inspects memory outside normal interpreter execution and must maintain definedness/provenance checks. Some output uses non-ASCII box characters for allocation displays, so consumers expecting ASCII-only dumps may need care.

## Test and Build Signals

Signals include `-Z dump-mir` and `--unpretty=mir` tests, graphviz dump smoke tests, MIR UI expected-output updates, const allocation rendering tests, and coverage/coroutine dump tests. Running with and without `mir-include-spans`, `dump_mir_graphviz`, `dump_mir_exclude_alloc_bytes`, and pass-number options exercises key branches.
